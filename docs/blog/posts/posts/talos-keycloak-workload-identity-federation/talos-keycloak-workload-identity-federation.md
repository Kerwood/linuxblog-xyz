---
title: "Workload Identity Federation Between a Talos Cluster and Keycloak"
description: "Give a Talos Kubernetes cluster a public OIDC issuer, expose only its discovery endpoints with k8s-apiserver-oidc-reverse-proxy, and let pods exchange their service account token for a Keycloak token without any client secret."
date:
  created: 2026-12-11 21:07:42
authors:
  - kerwood
slug: talos-keycloak-workload-identity-federation
categories:
  - "Kubernetes"
  - "Identity"
links:
  - blog/posts/posts/talos-cluster-on-proxmox/talos-cluster-on-proxmox.md
  - blog/posts/posts/talos-cilium-bgp-mikrotik/talos-cilium-bgp-mikrotik.md
  - blog/posts/posts/setup-keycloak-with-docker-compose/setup-keycloak-with-docker-compose.md
  - blog/posts/posts/entra-id-federated-credential/entra-id-federated-credential.md
tags:
  - "kubernetes"
  - "keycloak"
  - "talos"
---

In this post, I’ll give a Talos Kubernetes cluster a public OIDC issuer URL, expose only its discovery endpoints to the internet, and set up Keycloak to trust the service account tokens it issues. A pod can then trade its Kubernetes token for a Keycloak token, without a client secret anywhere in sight.

<!-- more -->




In [Simplifying Azure Authentication from Kubernetes with Workload Identity Federation](../entra-id-federated-credential/entra-id-federated-credential.md),
I used a GKE cluster, which comes with a public issuer out of the box. A self-hosted cluster doesn’t. Its issuer is
whatever Talos picked when the config was generated, usually the address of the Kubernetes API, and the keys that
sign the tokens are only available to clients that are already authenticated to that API.

For Keycloak, or anyone else, to trust tokens from the cluster, two things are needed.

- **A stable issuer URL.** It ends up in the `iss` claim of every service account token, and Keycloak compares it
  to the issuer it has been told to trust.
- **A reachable discovery endpoint.** Keycloak fetches `/.well-known/openid-configuration` from the issuer, and
  from there the JSON Web Key Set at `/openid/v1/jwks`, to verify the token signatures.

The issuer is just a setting in the Talos config. The discovery endpoint is the harder part. The API server serves
both documents, but I don’t want to expose the API server to the internet just to share two public files. Instead,
I’ll use [k8s-apiserver-oidc-reverse-proxy](https://github.com/gawsoftpl/k8s-apiserver-oidc-reverse-proxy), a small
reverse proxy that runs in the cluster and serves those two paths and nothing else.

Keycloak supports Kubernetes service account tokens as client credentials through a feature called federated client
authentication. This post requires **Keycloak 26.6 or newer**, where the feature is fully supported and enabled by
default. I’m using Keycloak 26.8.2.

The setup consists of the following.

| Component    | Version / Value                            |
|--------------|--------------------------------------------|
| Talos Linux  | v1.14.8                                    |
| Kubernetes   | 1.36.8                                     |
| Keycloak     | 26.8.2 (26.6 or newer required)            |
| OIDC proxy   | k8s-jwks-proxy chart 1.1.4                 |
| Issuer URL   | `https://k8s-oidc.example.com`             |
| Keycloak URL | `https://auth.example.com`, realm `master` |

Replace the host names with your own.

## How It Fits Together

1. The kubelet mounts a short-lived service account token in the pod, with Keycloak as the audience.
2. The pod sends the token to the Keycloak token endpoint as a client assertion.
3. Keycloak reads the `iss` claim and finds the Kubernetes identity provider with that issuer. If it doesn’t
   already have the signing keys, it fetches them from `https://k8s-oidc.example.com/openid/v1/jwks`.
4. That request lands on the OIDC reverse proxy in the cluster, which gets the keys from the Kubernetes API and
   returns them.
5. Keycloak verifies the signature, matches the `sub` claim to a client and issues an access token for that client.

## Creating the Talos Cluster

To test this, a single node is enough. I’m building a fresh cluster with one control plane node at `10.0.0.21`,
the same way as in [A Simple Talos Kubernetes Cluster on Proxmox](../talos-cluster-on-proxmox/talos-cluster-on-proxmox.md),
just without the workers. Create the VM as described there, and come back here when it is in maintenance mode.

### Configuring the Issuer

By default, Talos uses the Kubernetes API endpoint as the issuer URL, which would be `https://10.0.0.21:6443` here.
That is a private address, and nobody outside the network can fetch anything from it. The issuer is set with the
`KubeServiceAccountConfig` document instead. Create a patch file called `issuer.yaml`.

```yaml title="issuer.yaml"
apiVersion: v1alpha1
kind: KubeServiceAccountConfig
issuer:
  issuerURL: https://k8s-oidc.example.com
```

The `issuerURL` is what goes into the `iss` claim of every service account token. It doesn’t have to point at the
Kubernetes API. The API server builds the `jwks_uri` in the discovery document from it, as
`https://k8s-oidc.example.com/openid/v1/jwks`, which is one of the two paths the OIDC reverse proxy will serve
later in the post.

!!! tip "Pick the issuer before creating the cluster"

    Every token the cluster hands out carries the issuer, so changing it later means that all running pods hold
    tokens the API server no longer trusts, until the kubelet refreshes them. Setting it from the start avoids that
    completely.

### Allowing Workloads on the Control Plane

By default, Talos taints control plane nodes so normal workloads don’t run there. With a single node, that would
leave the reverse proxy and the demo pod with nowhere to go. Create a patch called `controlplane-patch.yaml` that
removes the taint.

```yaml title="controlplane-patch.yaml"
apiVersion: v1alpha1
kind: KubeNodeConfig
taints:
  node-role.kubernetes.io/control-plane:
    $patch: delete
```

### Generating the Configuration

Generate the cluster secrets and the configuration, with both patches on the control plane.

```sh
SCHEMATIC=ce4c980550dd2ab1b17bbf2b08801c7eb59418eafe8f279833297925d67c7515
TALOS=v1.14.8
K8S=1.36.8

talosctl gen secrets -o secrets.yaml

talosctl gen config homelab https://10.0.0.21:6443 \
  --with-secrets secrets.yaml \
  --install-image factory.talos.dev/nocloud-installer/$SCHEMATIC:$TALOS \
  --kubernetes-version $K8S \
  --config-patch-control-plane @issuer.yaml \
  --config-patch-control-plane @controlplane-patch.yaml
```

The Kubernetes version is pinned with `--kubernetes-version`, instead of relying on the default of your `talosctl`
version.

### Bootstrapping the Cluster

Apply the config, bootstrap etcd and fetch the kubeconfig, just like in the Proxmox post. The `worker.yaml` file is
not used.

```sh
talosctl apply-config --insecure -n 10.0.0.21 -f controlplane.yaml

talosctl config merge ./talosconfig
talosctl config endpoint 10.0.0.21
talosctl config node 10.0.0.21

talosctl bootstrap
talosctl health

talosctl kubeconfig
```

When the cluster is up, check the issuer in the discovery document.

```sh
kubectl get --raw /.well-known/openid-configuration | jq
```

```json
{
  "issuer": "https://k8s-oidc.example.com",
  "jwks_uri": "https://k8s-oidc.example.com/openid/v1/jwks",
  "response_types_supported": [
    "id_token"
  ],
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ]
}
```

## Exposing the Discovery Endpoints

Keycloak needs to reach `https://k8s-oidc.example.com/.well-known/openid-configuration` and
`https://k8s-oidc.example.com/openid/v1/jwks`. The API server already serves both, so the obvious solution is to
expose the API server and let anonymous users read those two paths. I don’t like that idea.

- **The whole API is exposed.** Even if the anonymous user can only read two paths, everything else in the API
  server is now reachable from the internet, waiting for the next authentication bug or leaked kubeconfig.
- **Anonymous users get access.** By default, the `system:service-account-issuer-discovery` role is only bound to
  the `system:serviceaccounts` group. To make the endpoints public, you have to bind it to `system:unauthenticated`,
  which means every anonymous request from the internet is let into the API server.
- **Every request hits the API server.** Anyone can hammer it as much as they like.

[k8s-apiserver-oidc-reverse-proxy](https://github.com/gawsoftpl/k8s-apiserver-oidc-reverse-proxy) fixes all three.
It is a small Go service that runs as a pod in the cluster and only knows two paths, `/.well-known/openid-configuration`
and `/openid/v1/jwks`. Any other path returns a `404`, and every request is turned into a `GET` towards the API
server, so there is nothing else to reach through it.

It authenticates to the API server with its own service account token, so the discovery role never has to be
granted to anonymous users, and it verifies the API server certificate with the in-cluster CA. The responses are
cached in memory for two minutes, so the API server only sees a couple of requests, no matter how many hit the
proxy. The API server itself stays on the internal network, and only the proxy is exposed.

### Configuring the Proxy

The proxy has a Helm chart, which can create either an Ingress or a Gateway API `HTTPRoute`. A plain Talos cluster has
no way of exposing it yet, so you need one of the two. I’m using the Cilium Gateway from
[Talos and Cilium with BGP Load Balancing on MikroTik](../talos-cilium-bgp-mikrotik/talos-cilium-bgp-mikrotik.md).
Create a values file called `k8s-jwks-proxy.yaml`.

```yaml title="k8s-jwks-proxy.yaml"
httpRoute:
  enabled: true
  gatewayName: main
  gatewayNamespace: cilium-gateway
  hostnames:
    - k8s-oidc.example.com
```

The default rules of the `HTTPRoute` only match the two discovery paths exactly, so the Gateway doesn’t even forward
anything else to the proxy.

### Adding an HTTPS Listener

The issuer must be served over HTTPS with a certificate that Keycloak trusts, and the Gateway in the Cilium post
only has an HTTP listener. Add an HTTPS listener for the issuer host name, with a certificate from
[cert-manager](https://cert-manager.io). I’m assuming cert-manager is already installed with a `ClusterIssuer`
called `letsencrypt`. Replace it with your own.

Create the certificate in the same namespace as the Gateway, so the Gateway can use the secret without a
`ReferenceGrant`.

```yaml title="k8s-oidc-certificate.yaml"
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: k8s-oidc
  namespace: cilium-gateway
spec:
  secretName: k8s-oidc-tls
  dnsNames:
    - k8s-oidc.example.com
  issuerRef:
    kind: ClusterIssuer
    name: letsencrypt
```

Then add the `https` listener to the Gateway from the Cilium post.

```yaml title="cilium-gateway.yaml" hl_lines="18-29"
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main
  namespace: cilium-gateway
spec:
  gatewayClassName: cilium
  addresses:
    - type: IPAddress
      value: 10.0.100.20
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
    - name: https
      protocol: HTTPS
      port: 443
      hostname: k8s-oidc.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: k8s-oidc-tls
      allowedRoutes:
        namespaces:
          from: All
```

Apply both, and wait for the certificate to be ready.

```sh
kubectl apply -f k8s-oidc-certificate.yaml
kubectl apply -f cilium-gateway.yaml
kubectl -n cilium-gateway get certificate k8s-oidc
```

The `HTTPRoute` from the chart doesn’t name a listener, so it attaches to both, and the issuer is served on port
443 with a valid certificate.

### Installing the Chart

Install the chart.

```sh
helm repo add k8s-jwks-proxy https://gawsoftpl.github.io/k8s-apiserver-oidc-reverse-proxy
helm repo update

helm install k8s-jwks-proxy k8s-jwks-proxy/k8s-jwks-proxy \
  --namespace k8s-jwks-proxy \
  --create-namespace \
  --values k8s-jwks-proxy.yaml
```

The proxy runs as a non-root user with a read-only root filesystem and all capabilities dropped. Its service account
needs no extra permissions, since Kubernetes binds the `system:service-account-issuer-discovery` role to all service
accounts by default.

Test the endpoints from outside the cluster. The discovery document should be the same as the one from
`kubectl` earlier.

```sh
curl -s https://k8s-oidc.example.com/.well-known/openid-configuration | jq
```

The JWKS endpoint returns the public keys that Keycloak uses to verify the tokens.

```sh
curl -s https://k8s-oidc.example.com/openid/v1/jwks | jq
```

```json
{
  "keys": [
    {
      "use": "sig",
      "kty": "RSA",
      "kid": "Xq2Zr5gJ6mGq4oPz8w1bL0FhK3tYcVnE9dUaR7sWiMo",
      "alg": "RS256",
      "n": "uZ1z...",
      "e": "AQAB"
    }
  ]
}
```

## Setting Up Keycloak

If you don’t have Keycloak running yet, see [Setting Up Keycloak with Docker Compose](../setup-keycloak-with-docker-compose/setup-keycloak-with-docker-compose.md).
I’m using the `master` realm on `https://auth.example.com`.

### Updating the Client Authentication Flow (Existing Realms Only)

This step is only needed if the realm was created on a Keycloak older than 26.6, and Keycloak has since been
upgraded. A newer realm already has the federated authenticator, and you can skip to the next section.

To check, go to **Authentication** in the realm and open the flow where the **Used by** column says
**Client authentication flow**. That is the built-in **clients** flow unless you have changed it. If
**Signed JWT - Federated** is one of its steps, skip ahead. If not, add it. Built-in flows can’t be edited, so
duplicate it first.

1. On the **clients** flow, click the three dots and select **Duplicate**. Call it `clients-federated`.
2. Open the new flow, click **Add step** and select **Signed JWT - Federated**.
3. Set its requirement to **Alternative**, like the other steps in the flow.
4. Click **Action** and select **Bind flow**. Choose **Client authentication flow**.

### Creating the Kubernetes Identity Provider

The identity provider tells Keycloak which issuer to trust and where to find its keys.

1. Go to **Identity providers** and select **Kubernetes** from the **Add provider** list.
2. Fill in the fields.
    - **Alias**  
      A name that the clients use to refer to the provider. I’m using `talos-homelab`.
    - **Kubernetes Issuer URL**  
      `https://k8s-oidc.example.com`. It must match the `iss` claim of the tokens exactly.
    - **Issuer discovery URL**  
      `https://k8s-oidc.example.com`. Keycloak appends `/.well-known/openid-configuration` and looks up the JWKS URL
      when you save.
    - **Max expiration for Client Assertions**  
      The longest token lifetime Keycloak accepts, in seconds. Leave it empty for the default of `3600`. If you set
      it, keep it at or above the `expirationSeconds` of your pods, and no lower than `600`, the shortest token
      Kubernetes issues.
3. Click **Add**.

Each Kubernetes identity provider in a realm must have its own issuer. If you want several clusters to trust the
same realm, give each of them its own issuer URL, for example `https://k8s-oidc-prod.example.com` and
`https://k8s-oidc-lab.example.com`, and create an identity provider per cluster.

### Creating the Client

1. Go to **Clients** and click **Create client**.
2. Keep **OpenID Connect** as the type, set the **Client ID** to `k8s-demo` and click **Next**.
3. Enable **Client authentication** and **Service account roles**. Disable **Standard flow** and
   **Direct access grants**, since the client is only used by a workload. Click **Next** and **Save**.
4. Go to the **Credentials** tab of the client and set the fields.
    - **Client Authenticator**  
      `Signed JWT - Federated`
    - **Identity provider**  
      `talos-homelab`
    - **Federated subject**  
      `system:serviceaccount:default:keycloak-demo`. This is the `sub` claim of the service account token, and it
      always has the format `system:serviceaccount:<namespace>:<service-account-name>`. In this example, `default`
      is the namespace the pod runs in, and `keycloak-demo` is the name of the service account.
5. Click **Save**.

There is no client secret to copy anywhere. The only credential is the token that the kubelet mounts in the pod. It
lives for 10 minutes in this example and is rotated automatically, and Keycloak rejects any token that lives longer
than the **Max expiration for Client Assertions** on the identity provider.

Use a dedicated service account for each client, and never the `default` one. Every pod in a namespace without an
explicit service account runs as `default`, so trusting it means trusting all of them.

## Getting a Keycloak Token from a Pod

To test the setup, I’ll deploy a simple `alpine` pod, exec into it and do the token exchange by hand.

The deployment mounts a projected service account token at `/var/run/secrets/tokens/keycloak-token`. The audience
is the issuer URL of the Keycloak realm, so the token can’t be used against the Kubernetes API, and a token meant for
something else can’t be used against Keycloak.

```yaml title="keycloak-demo.yaml" hl_lines="33"
apiVersion: v1
kind: ServiceAccount
metadata:
  name: keycloak-demo
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: keycloak-demo
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: keycloak-demo
  template:
    metadata:
      labels:
        app.kubernetes.io/name: keycloak-demo
    spec:
      serviceAccountName: keycloak-demo
      containers:
      - image: docker.io/alpine:latest
        name: keycloak-demo
        command: ["sleep", "infinity"]
        volumeMounts:
        - mountPath: /var/run/secrets/tokens/
          name: keycloak-token
          readOnly: true
      volumes:
      - name: keycloak-token
        projected:
          sources:
          - serviceAccountToken:
              audience: https://auth.example.com/realms/master
              expirationSeconds: 600
              path: keycloak-token
```

Deploy it to the `default` namespace and exec into the pod.

```sh
kubectl apply -f keycloak-demo.yaml
kubectl exec -it deploy/keycloak-demo -- sh
```

Install `curl` and `jq`.

```sh
apk update && apk add curl jq
```

Store the token in a variable and look at its claims.

```sh
TOKEN=$(cat /var/run/secrets/tokens/keycloak-token)
echo "$TOKEN" | jq -R 'split(".")[1] | @base64d | fromjson'
```

```json
{
  "aud": [
    "https://auth.example.com/realms/master"
  ],
  "exp": 1765484400,
  "iat": 1765483800,
  "iss": "https://k8s-oidc.example.com",
  "jti": "0c5d8f9e-2b4a-4f6e-9d1c-7a3b5e8f2c41",
  "kubernetes.io": {
    "namespace": "default",
    "node": {
      "name": "talos-xyz-abc",
      "uid": "6f1e2d3c-4b5a-4968-8776-5a4b3c2d1e0f"
    },
    "pod": {
      "name": "keycloak-demo-7c9d8b6f5d-x2k4p",
      "uid": "a1b2c3d4-e5f6-4789-90ab-cdef12345678"
    },
    "serviceaccount": {
      "name": "keycloak-demo",
      "uid": "f0e1d2c3-b4a5-4697-8879-6a5b4c3d2e1f"
    }
  },
  "nbf": 1765483800,
  "sub": "system:serviceaccount:default:keycloak-demo"
}
```

The `iss` is the issuer of the cluster, and the `sub` matches the federated subject on the client.

Send the token to the Keycloak token endpoint as a client assertion, and store the access token in a variable.
Remember to replace `auth.example.com` with the host name of your own Keycloak, and `master` with your realm if you
use another one.

```sh
ACCESS_TOKEN=$(curl -s https://auth.example.com/realms/master/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer" \
  --data-urlencode "client_assertion=$TOKEN" | jq -r '.access_token')
```

Notice that there is no `client_id` and no `client_secret` in the request. Keycloak finds the identity provider from
the `iss` claim and the client from the `sub` claim.

If `$ACCESS_TOKEN` is `null`, the request failed. Run the `curl` command again without `| jq -r '.access_token'`
at the end to see the whole response, including the error from Keycloak.

Print the access token to see its contents.

```sh
echo "$ACCESS_TOKEN" | jq -R 'split(".")[1] | @base64d | fromjson'
```

In the example below, I’ve removed irrelevant properties.

```json
{
  "iss": "https://auth.example.com/realms/master",
  "aud": "account",
  "sub": "3f9a1c2e-7b4d-4e8f-a6c5-1d2e3f4a5b6c",
  "typ": "Bearer",
  "azp": "k8s-demo",
  "preferred_username": "service-account-k8s-demo",
  "scope": "profile email",
  "client_id": "k8s-demo",
  ...
}
```

The pod is now authenticated as the `k8s-demo` client, and can use the token against any API that trusts the
`master` realm.

## Troubleshooting

These are the most common mistakes.

- **The flow is missing Signed JWT - Federated.** The realm existed before the feature was enabled, and its client
  authentication flow doesn’t have the federated authenticator. The
  regular Signed JWT authenticator takes the request instead, and can’t find a client for the token. Follow the
  steps in [Updating the Client Authentication Flow](#updating-the-client-authentication-flow-existing-realms-only).
- **The audience is wrong.** The `aud` claim must be the issuer URL of the Keycloak realm, like
  `https://auth.example.com/realms/master`.
- **The issuer doesn’t match.** Compare the `iss` claim with the **Kubernetes Issuer URL** on the identity provider.
  They must match exactly, including any trailing slash.
- **The subject doesn’t match.** Check the namespace and the service account name in the **Federated subject** of
  the client.
- **The token has expired.** The kubelet refreshes the token file, so read it again instead of reusing an old
  variable.
- **Keycloak can’t fetch the keys.** Keycloak must be able to reach the JWKS endpoint. Test it from the
  Keycloak host.

    ```sh
    curl -s https://k8s-oidc.example.com/openid/v1/jwks
    ```

## Where to Use This?

Any workload that needs a Keycloak client can use this instead of a client secret stored in a Kubernetes Secret.
For example:

- a backend service calling another API that is protected by Keycloak
- a job or controller that manages users, groups or clients through the Keycloak admin API
- a CI runner in the cluster that needs a token for an internal service

There is no secret to rotate, nothing to leak in a Git repository, and the trust is limited to one service account
in one namespace on one cluster.

The public issuer is useful on its own as well. With the discovery endpoints exposed, the same cluster can federate
with Entra ID, Google Cloud or AWS, exactly like the GKE cluster in the
[Entra ID post](../entra-id-federated-credential/entra-id-federated-credential.md).

## References

- [Talos KubeServiceAccountConfig](https://docs.siderolabs.com/talos/v1.14/reference/configuration/kubernetes/kubeserviceaccountconfig)
- [k8s-apiserver-oidc-reverse-proxy](https://github.com/gawsoftpl/k8s-apiserver-oidc-reverse-proxy)
- [Keycloak Server Administration Guide, Kubernetes identity providers](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_kubernetes)

---
