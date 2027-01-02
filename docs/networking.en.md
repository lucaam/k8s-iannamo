# Networking

## Request path

```mermaid
flowchart LR
    client(["Client on the LAN"]) -->|"HTTPS to the MetalLB IP"| traefik["Traefik<br/>2 replicas"]
    traefik -->|"HTTPRoute, by hostname"| app["App Service"]
    traefik -.->|"forward auth"| outpost["Authentik<br/>embedded outpost"]
    traefik -->|"no route matches"| notfound["catch-all route<br/>404 page"]
    client -->|"other MetalLB IPs"| direct["MQTT, Zigbee2MQTT,<br/>Matter, Immich API"]
```

Web traffic enters through Traefik on one MetalLB address. A few services
have their own MetalLB address and are reached directly, without Traefik and
without Authentik.

## LAN addresses { #lan-addresses }

The cluster sits on the home network `192.168.178.0/24`, next to the router
(`.1`, also the upstream DNS server) and the Proxmox host (`.162`, NFS server
and exporters). MetalLB hands out `192.168.178.10`–`192.168.178.40` in layer 2
mode; every Service asks for a fixed address with the
`metallb.io/loadBalancerIPs` annotation.

| Address | Service | Ports | Notes |
|---|---|---|---|
| `192.168.178.10` | `traefik/traefik` | 80, 443 | all web traffic |
| `192.168.178.11` | `zigbee2mqtt/zigbee2mqtt` | 8080 | Zigbee2MQTT frontend, no authentication |
| `192.168.178.12` | `home-assistant/home-assistant`, `mqtt/mosquitto` | 8080, 1883 | one address shared by two Services (`metallb.io/allow-shared-ip`) |
| `192.168.178.14` | `home-assistant-matter-server/home-assistant-matter-server` | 5580 | Matter Server WebSocket API, no authentication |
| `192.168.178.15` | `immich/immich-server` | 2283, 8081, 8082 | Immich API and its metrics ports |

Home Assistant and the Matter Server also use host networking, for device
discovery, so they answer on the IP of the node they run on as well (ports
8123 and 5580).

## Traefik and the Gateway API { #traefik-and-the-gateway-api }

### Gateway

One Gateway, `traefik/traefik-gateway` (class `traefik`), defined in
`infrastructure/traefik/gateway.yaml`, accepts routes from every namespace:

| Listener | Port in the pod | Port on the LAN | Protocol | TLS |
|---|---|---|---|---|
| `web` | 8000 | 80 | HTTP | – (redirected to HTTPS) |
| `websecure` | 8443 | 443 | HTTPS | Secret `wildcard-apps-tls` |
| `websecure-merlofiorillo-shop` | 8443 | 443 | HTTPS, `shop.merlofiorillo.it` only | Secret `merlofiorillo-shop-tls` |

`websecure-merlofiorillo-shop` accepts routes from the `merlofiorillo-shop`
namespace only. Its certificate stays off `websecure` because Traefik drops
a listener whose certificate cannot be loaded: a failed issuance for the shop
leaves every other route up.

!!! note "Two definitions of the same Gateway"
    The Traefik chart renders a Gateway with the same name, with only the
    `web` listener, because its `gateway` values are left at their defaults.
    The object is therefore written by both Helm and Flux; Flux reapplies
    `gateway.yaml`, with both listeners, at every reconciliation.

### Entry points

- `web` redirects every request to `websecure` with HTTPS.
- `websecure` terminates TLS with the wildcard certificate, also set as the
  default certificate of the Traefik TLS store, and allows 600 seconds for
  reads, writes and idle connections, so that large uploads do not time out.
- Error pages are applied per route, not on the entry point. A route rule
  with an `ExtensionRef` filter to the `errors` Middleware of its namespace
  (`middleware-errors.yaml` in the app directory) gets the matching page from
  the `traefik-error-pages` nginx Deployment (HTML files in
  `infrastructure/traefik/error-pages/`) for a 404, 500 or 503. This also
  replaces the JSON error bodies of APIs, so an app whose API answers these
  codes with its own body leaves the filter out. Put the filter first, so it
  also covers the responses of the other middlewares of the rule.
- The `catch-all` HTTPRoute takes the requests that match no other route and
  answers with a real 404, so a monitor notices when a route disappears.
- The apps see the real client address. The `traefik` Service has
  `externalTrafficPolicy: Local`, so connections keep their source address,
  and `websecure` trusts the `X-Forwarded-For` header only from the
  Cloudflare edge ranges (`forwardedHeaders.trustedIPs`). A request through
  Cloudflare carries the visitor's address. A request from the LAN or
  straight to the router carries its own. MetalLB announces
  `192.168.178.10` only from a node with a ready Traefik pod, so the two
  replicas are spread over the two workers. The Cloudflare ranges come from
  `https://www.cloudflare.com/ips-v4` and are updated by hand.
- Routes on `${DOMAIN}` (and `immich.lan`, the Alexa host) accept connections
  only from the Cloudflare edge, the LAN and the pods: the `origin-allowlist`
  Middleware of each namespace, the first filter of every rule. The router
  forwards 443 straight to Traefik, so without it a client calling the home
  IP directly would skip Cloudflare and its geo block. The shop stays open,
  because its hostnames are DNS only.

### Routes

Every app publishes itself with an HTTPRoute attached to the `websecure`
listener:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example
  namespace: example
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: websecure
  hostnames:
    - "example.${DOMAIN}"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      filters:
        # Traefik error pages; leave it out if the API answers 404/500/503
        # with its own body (see Entry points).
        - type: ExtensionRef
          extensionRef:
            group: traefik.io
            kind: Middleware
            name: errors
        # Only for apps without their own login, see below.
        - type: ExtensionRef
          extensionRef:
            group: traefik.io
            kind: Middleware
            name: authentik-forward-auth
      backendRefs:
        - name: example
          port: 8080
```

| Hostname | Route | Access |
|---|---|---|
| `auth.${DOMAIN}` | created by the Authentik chart | Authentik login |
| `home.${DOMAIN}` | `home-assistant/home-assistant` | Home Assistant login |
| `code-home.${DOMAIN}` | `home-assistant/home-assistant-codeserver` | forward auth |
| `immich.${DOMAIN}` | `immich/immich` | Immich login |
| `gatus.${DOMAIN}` | `gatus/gatus` | OIDC |
| `grafana.${DOMAIN}` | `grafana/grafana` | OIDC |
| `prometheus.${DOMAIN}` | `prometheus/prometheus` | forward auth |
| `traefik.${DOMAIN}` | IngressRoute of the Traefik chart | forward auth |
| `trek.${DOMAIN}` | `trek/trek` | OIDC |
| `social-media-reuploader.${DOMAIN}` | `social-media-reuploader/social-media-reuploader-gui` | OAuth |
| `ikea-scraper.${DOMAIN}` | `ikea-scraper/ikea-scraper-gui` (created by the chart) | OAuth |
| `oilmillsoft.${DOMAIN}` | `oilmillsoft/oilmillsoft` | OIDC |
| `shop.merlofiorillo.it` | `merlofiorillo-shop/wordpress`, on `websecure-merlofiorillo-shop` | WordPress login; installer blocked |
| `soulsync.${DOMAIN}` | `media/soulsync` | forward auth |
| `slskd.${DOMAIN}` | `media/slskd` | forward auth |
| `prowlarr.${DOMAIN}` | `media/prowlarr` | forward auth |
| `transmission.${DOMAIN}` | `media/transmission` | forward auth |
| `homelab.${DOMAIN}` | `external-services/external-http` | forward auth |
| `immich`, `immich.lan` | `immich/immich-internal`, on `web` and `websecure` | Immich login |

The wildcard certificate covers `*.${DOMAIN}` and `*.home.${DOMAIN}` only:
other names, such as `immich.lan`, get a certificate that does not match them.
`shop.merlofiorillo.it` has its own certificate, on its own listener.

## Forward authentication { #forward-auth }

Apps without their own login are protected by the Traefik middleware
`authentik-forward-auth`, which asks the Authentik embedded outpost
(`ak-outpost-authentik-embedded-outpost.authentik:9000`) about every request:

```mermaid
sequenceDiagram
    participant B as Browser
    participant T as Traefik
    participant O as Authentik outpost
    participant A as App
    B->>T: request to a protected host
    T->>O: forward auth check
    alt no valid session
        O-->>B: redirect to the Authentik login
        B->>T: log in, then the outpost callback on the same host
        T->>O: /outpost.goauthentik.io/ (route authentik-outpost)
        O-->>B: session cookie and redirect to the app
    else valid session
        O-->>T: 200 with the X-authentik-* headers
        T->>A: request with the identity headers
        A-->>B: response
    end
```

- An HTTPRoute can only use a Middleware of its own namespace, so the
  middleware is copied where it is needed: `traefik` (dashboard),
  `home-assistant`, `prometheus`, `external-services` and `media`.
- The HTTPRoute `authentik/authentik-outpost` sends `/outpost.goauthentik.io`
  on every host under `${DOMAIN}` to the outpost, which completes the login.
- The middleware forwards the `X-authentik-*` headers (user name, groups,
  e-mail, JWT) to the app.

## DNS { #dns }

**Inside the cluster**, CoreDNS runs as installed by Talos, but its Corefile
comes from `infrastructure/kube-system/coredns-config.yaml`:

- `cluster.local` and the reverse zones are answered by the `kubernetes`
  plugin;
- every other name is forwarded to the router, `1.1.1.1` and `8.8.8.8` in
  round robin, with a 300 second cache;
- the `lan` zone goes to the router only, so that names like `immich.lan`
  resolve.

Talos writes its own Corefile again during a Kubernetes upgrade
(`talosctl upgrade-k8s`); Flux puts this one back at its next reconciliation.

**Public DNS** is hosted on Cloudflare. cert-manager creates the DNS-01
challenge records with an API token; the other records, and any port
forwarding on the router, are managed outside this repository.

## Pod network

flannel, the Talos default, provides the pod network. flannel does not enforce
NetworkPolicies: every pod can reach every other pod and Service. See
[Security and secrets](security.md#network).
