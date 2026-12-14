# Networking: Cilium, Gateway API, and the mesh evolution

Cluster networking in 2026 has three layers that used to be sold as separate products: **CNI** (Pods can reach Pods), **north-south routing** (the Internet can reach Services), and **service mesh** (identity, L7 policy, retries). The winning CNI is eBPF-based [Cilium](https://cilium.io/) (CNCF graduated, October 2023). The winning north-south API is [Gateway API](https://gateway-api.sigs.k8s.io/), whose Standard channel in v1.6 includes HTTP, gRPC, TLS, TCP, and UDP. The mesh question is no longer “Istio or Linkerd?” — it is “do you need L7 at all, and if so, sidecar, ambient, or Cilium’s Envoy datapath?”

Two calendar facts dominate this layer:

- The community [ingress-nginx controller retired in March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/). Existing Deployments still route traffic; they will never get another CVE patch.
- [Istio ambient mode](https://www.cncf.io/blog/2024/11/07/fast-secure-and-simple-istios-ambient-mode-reaches-general-availability-in-v1-24/) has been **GA since Istio 1.24** (November 2024). Current Istio is [1.32.1](https://istio.io/latest/news/releases/1.32.x/announcing-1.32.1/) (2 December 2026; 1.32.0 on 9 November), supported on Kubernetes 1.33–1.37 — 1.32.1 is a mandatory security update ([ISTIO-SECURITY-2026-010](https://istio.io/latest/news/security/istio-security-2026-010/); details below). For ambient adopters its headline is a **single east-west gateway for mixed ambient + sidecar meshes** (an `AUTO_PASSTHROUGH` listener on port 15443, `AMBIENT_ENABLE_MULTI_NETWORK`), plus utilization-based load balancing via ORCA load reports, HTTPRoute-targeted AuthorizationPolicy (experimental), and a configurable default inbound retry policy. The 1.31 line it supersedes (1.31.0 on 31 August 2026, then four security patches in seven weeks: 1.31.1 on 21 September fixed [ISTIO-SECURITY-2026-006](https://istio.io/latest/news/security/istio-security-2026-006/) — 13 Envoy/Istio CVEs including a BackendTLSPolicy fail-open on sidecars — 1.31.2 on 15 October fixed [ISTIO-SECURITY-2026-007](https://istio.io/latest/news/security/istio-security-2026-007/) — an AuthorizationPolicy method-case bypass over HTTP/2 and an ambient-mode istiod crash — 1.31.3 on 21 October fixed [ISTIO-SECURITY-2026-008](https://istio.io/latest/news/security/istio-security-2026-008/) — CVE-2026-111943, the compromised eMudhra intermediates, blocked via Go 1.26.10 and ztunnel rustls-webpki 0.103.16 — and 1.31.4 in early November fixed [ISTIO-SECURITY-2026-009](https://istio.io/latest/news/security/istio-security-2026-009/) — seven CVEs led by an ambient-mode mTLS bypass where a port-level STRICT PeerAuthentication was skipped under a mesh-wide STRICT policy with workload-mode PERMISSIVE (CVSS 8.2); 1.30.6/1.30.7/1.30.8 and 1.29.9 carry the corresponding fixes). Cilium 1.20 (July 2026) ships Gateway API 1.6.1 support; **Cilium 1.21 is still pre-release** (v1.21.0-pre.5, 3 December 2026 — Kubernetes ClusterNetworkPolicy support and operator CRD installation now default-on; final targeted for early February 2027) — do not upgrade production to it. Cilium's stable line is 1.20.x (**v1.20.4**, 23 October — out-of-band patch for CVE-2026-111943 plus a fix for the 1.20.3 BackendTLSPolicy regression).

## What it is

### Cilium (eBPF CNI)

Cilium replaces kube-proxy and a traditional CNI plugin with eBPF programs attached to kernel hooks (TC, XDP, cgroup, socket). It provides:

- Pod networking (VXLAN/Geneve overlay or native routing / cloud ENI)
- Identity-aware NetworkPolicy and CiliumNetworkPolicy (L3–L7)
- Hubble observability (flows, DNS, HTTP)
- kube-proxy replacement (eBPF service load-balancing)
- Optional Gateway API / Ingress, Cluster Mesh, and a service-mesh datapath (eBPF L4 + Envoy L7)

Cilium 1.20 added an extensible datapath plugin interface, IPv6 ENI IPAM (beta), Gateway API 1.6.1, MCS-API v0.5.2, and a `cluster-mesh` policy entity. Actively maintained branches as of mid-2026 included 1.19 and 1.18; prefer 1.20.x on new clusters.

```mermaid
flowchart LR
  PodA[Pod A] --> vethA[veth / netns]
  vethA --> BPF[eBPF datapath]
  BPF --> Enc{overlay or native}
  Enc --> NodeB[Peer node]
  NodeB --> PodB[Pod B]
  BPF --> Hubble[Hubble]
  BPF --> Envoy[Envoy L7 proxy<br/>when policy needs HTTP]
  BPF --> Pol[CiliumNetworkPolicy]
```

### Gateway API

[Gateway API](https://gateway-api.sigs.k8s.io/) is a SIG-Network CRD set that replaces most Ingress use cases and, via the [GAMMA initiative](https://gateway-api.sigs.k8s.io/mesh/), also configures east-west mesh routing.

**Standard channel as of v1.7.0** ([project README](https://github.com/kubernetes-sigs/gateway-api), [v1.6 blog](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/)):

| Resource | Status | Role |
| --- | --- | --- |
| GatewayClass | GA (`v1`) | Infrastructure: which controller implements Gateways |
| Gateway | GA | Listeners, addresses, TLS certs — Chihiro the cluster operator |
| HTTPRoute / GRPCRoute | GA | L7 routing — Ana the app developer |
| TLSRoute / TCPRoute / UDPRoute | GA in v1.6 | L4 / TLS passthrough |
| BackendTLSPolicy | GA (Standard since v1.4) | TLS from gateway to backend |
| ReferenceGrant | GA | Cross-namespace secret/service refs |
| ListenerSet | GA | Extra listeners without rewriting the Gateway |
| HTTPRoute retries | Standard in v1.7 | Per-rule `codes` / `attempts` (GEP-1731) |

Experimental resources now live in `gateway.networking.x-k8s.io` with an `X` prefix (e.g. `XBackend`). Do not put those in a PCI workload.

**Gateway API v1.7.0 is GA** (5–8 November 2026,
[release](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0)).
The headline promotion is **HTTPRoute retries (GEP-1731) to the Standard
channel** — `retry.codes` / `retry.attempts` on the HTTPRoute rule
(`retry.backoff` stays implementation-specific; attempts can be set to 0
to disable retries per rule). **TLSRouteMixedMode also moved to
Standard.** The Experimental channel keeps growing: `XBackend` gained an
`EndpointSelector` type routing to in-cluster Pods by label plus session
persistence for it, an `XTelemetryPolicy` for distributed tracing landed
(GEP-4768), per-address Gateway routability (GEP-5093) is in flight, and
pre-routing listener filters are attachable via `ListenerSet`
(GEP-5224). Production clusters should now plan the v1.6 → v1.7
Standard-channel move around the retry promotion; verify your
controller's v1.7 conformance for retries before relying on it.

GAMMA (mesh) has been Standard since Gateway API v1.1.0: you attach HTTPRoutes to Services instead of Gateways, and the mesh datapath honors them. Istio and Cilium both implement this.

```mermaid
flowchart TB
  Client[Client] --> GW[Gateway]
  GW --> HTTP[HTTPRoute]
  GW --> TCP[TCPRoute]
  HTTP --> SvcA[Service payments]
  HTTP --> SvcB[Service canary]
  TCP --> SvcC[Service postgres]
  MeshRoute[HTTPRoute parentRef Service] --> SvcA
```

**Conformance at v1.6** (implementations with reports on the release day): Agentgateway, Airlock Microgateway, GKE Gateway, kgateway, NGINX Gateway Fabric, Traefik. Cilium documents Gateway API support independently in its [service mesh docs](https://docs.cilium.io/en/stable/network/servicemesh/). v1.7 conformance reports are landing as implementations pick up the retries promotion — check your controller's report before relying on `HTTPRoute` retries.

### Service mesh: sidecar vs Istio ambient vs Cilium

A mesh is L4/L7 policy, mTLS identity, and telemetry **without changing application code**. Three production shapes exist in 2026:

| | Envoy sidecar (classic Istio / Linkerd-style) | Istio ambient | Cilium Service Mesh |
| --- | --- | --- | --- |
| Data plane | Envoy container in every Pod | Per-node **ztunnel** (Rust) for L4; optional **waypoint** Envoy for L7 | eBPF L4 in-kernel; Envoy only when L7 is configured |
| Upgrade | Restart every Pod to refresh the sidecar | Upgrade DaemonSet / waypoint independently | Upgrade Cilium / Envoy independently |
| mTLS | Proven, per-workload identity | GA; identity at ztunnel | Cilium mutual auth is **beta**; Hubble + policy identities exist at L3 |
| L7 (retries, HTTPRoute, JWT) | Full Envoy | Waypoint proxies (you opt in per Service/Namespace) | Envoy listeners / Gateway API / GAMMA |
| Multi-cluster | Istio multi-primary, GA for sidecars | Ambient multi-network: **GA** (announced KubeCon NA 2026) | Cilium Cluster Mesh, production (see [multi-cluster doc](multi-cluster-and-resilience.md)) |
| Resource cost | Highest | Low L4, higher if every namespace gets a waypoint | Lowest L4; Envoy cost only where L7 is used |

```mermaid
flowchart TB
  subgraph sidecar [Classic sidecar]
    App1[App] --- Envoy1[Envoy sidecar]
  end
  subgraph ambient [Istio ambient]
    App2[App] --> ZT[Node ztunnel L4]
    ZT --> WP[Waypoint Envoy L7]
  end
  subgraph cilium [Cilium]
    App3[App] --> EBPF[eBPF L4]
    EBPF --> CEnvoy[Envoy L7 if needed]
  end
```

Istio 1.29 enabled DNS capture and iptables reconciliation by default for ambient, and promoted multi-network ambient multi-cluster to beta. At KubeCon NA 2026 Istio declared **ambient multi-network generally available** — one mesh spanning clusters across networks, regions, and clouds for active-active workloads — alongside new **sidecar-to-Ambient migration** support and a **Traffic Extension API** for customizing traffic with Lua/Wasm without touching Envoy internals ([CNCF blog, 10 November 2026](https://www.cncf.io/blog/2026/11/10/istio-enables-global-availability-for-all-workloads-traditional-agentic-and-beyond/)). [Istio 1.31.0](https://istio.io/latest/news/releases/1.31.x/announcing-1.31/) (31 August 2026) added weighted ambient waypoint canaries, zone-aware Envoy load balancing, and an `istio-agentgateway-waypoint` GatewayClass. [Istio 1.32.0](https://istio.io/latest/news/releases/1.32.x/announcing-1.32/) (9 November 2026, K8s 1.33–1.37) is the release where **mixed ambient + sidecar meshes stop needing two east-west gateways**: an `istio-east-west` gateway with an `AUTO_PASSTHROUGH` listener on port 15443 now also carries sidecar multi-network traffic (`AMBIENT_ENABLE_MULTI_NETWORK`). Also new: **utilization-based load balancing** (DestinationRule `backendUtilization` from backend ORCA load reports), richer outlier detection (`outlierDetectionHttpErrorCodes`, `failurePercentageThreshold`), a `defaultInboundHttpRetryPolicy` mesh config, mesh-wide ProxyConfig with selectors, and experimental **AuthorizationPolicy targeting Gateway API HTTPRoutes**. Ambient + sidecar **coexistence** is a supported migration path (see OpenShift Service Mesh 3.4 notes based on Istio 1.30). [Istio 1.32.1](https://istio.io/latest/news/releases/1.32.x/announcing-1.32.1/) (2 December 2026) opens the 1.32 security line with [ISTIO-SECURITY-2026-010](https://istio.io/latest/news/security/istio-security-2026-010/) (backports 1.31.5 / 1.30.9): five HIGH led by an **unauthenticated mesh-wide istiod DoS** (xDS NACK nil-deref, CVSS 8.6) and **SAN smuggling** that could disclose another namespace's TLS key through SDS (CVSS 8.2, reported by OpenAI Security Research), plus an **ambient ztunnel gap** that ignored `trustDomains`/`notTrustDomains`/`source.trustDomain` in AuthorizationPolicy (CVSS 6.8 — review such policies before upgrading; where ztunnel cannot enforce them, ALLOW rules are omitted and DENY rules can deny more). Istio also bumped its bundled Gateway API to 1.7.0.

Cilium can **run next to Istio ambient**; the Cilium docs include a dedicated [Istio integration](https://docs.cilium.io/en/stable/network/servicemesh/istio/) page. Typical split: Cilium owns NetworkPolicy and Pod networking; Istio owns mTLS and L7 mesh.

## When to use

**Cilium as CNI** when you want one datapath for policy, observability, and (later) Gateway API / Cluster Mesh. This is the default in this repository.

**Gateway API** for every *new* ingress. It is the portable replacement for Ingress annotations. Use HTTPRoute for HTTP/gRPC, TCPRoute/UDPRoute for raw L4 (databases, DNS, game servers) as of v1.6.

**Istio ambient** when you need **workload identity and L7 policy** at fleet scale and you refuse to inject sidecars. Default to L4-only (ztunnel) and add waypoints only to the Services that need HTTP routing or JWT.

**Cilium Service Mesh / GAMMA** when Cilium is already the CNI, your L7 needs are modest (path routing, timeouts, Gateway API), and you do not want a second control plane.

**Sidecars** when a workload requires an Envoy filter, Wasm plugin, or retry/outlier behaviour that waypoints and Cilium Envoy do not yet expose, or when a compliance story is already written around per-Pod proxies.

## When NOT to use

- **Do not install a mesh “for observability.”** Hubble + OpenTelemetry sidecars (or eBPF) cover most of that without mTLS. Measure eBPF instrumentation inside the app's cgroup before committing — STCLab measured OpenTelemetry eBPF Instrumentation at +25% CPU (~2,400 req/s), and sampling doesn't help because probes run on every request ([CNCF post](https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/)).
- **Do not run ingress-nginx in production after March 2026.** It is unmaintained. F5’s separate NGINX Ingress Controller and NGINX Gateway Fabric are different projects; community `ingress-nginx` is the retired one. The first post-EOL CVE, [CVE-2026-116472](https://discuss.kubernetes.io/t/security-advisory-cve-2026-116472-ingress-nginx-mirror-target-self-dos/35554) (November 2026), is **unfixed by design**: an Ingress creator can DoS the data plane via the `mirror-target` annotation. SUSE's fork (1.15.2-prime1) ships a fix; mitigate the retired controller with admission control rejecting the annotation or `annotations-risk-level: Medium|Low`.
- **Do not enable Cilium L7 policy on every namespace on day one.** Every HTTP-aware rule redirects that traffic through Envoy and changes failure modes.
- **Do not treat Cilium mutual authentication as GA.** Docs still mark it **beta** with an explicit limitations list.
- **Do not put experimental Gateway API resources (`XBackend`, `XMesh`, `gateway.networking.x-k8s.io`) in regulated clusters.**
- **Do not mix kube-proxy iptables and Cilium kube-proxy-replacement without reading the upgrade guide.** Dual service datapaths duplicate or drop packets.
- **Do not assume ambient multi-cluster is GA.** It is beta as of Istio 1.29–1.31. Sidecar multi-cluster remains the conservative choice.
- **Do not put Istio 1.31 on Kubernetes 1.37** until the Istio support matrix lists it. 1.31’s published range is 1.32–1.36.

## Trade-offs

| Approach | Gain | Cost |
| --- | --- | --- |
| Cilium eBPF CNI | Fast, identity-aware policy, Hubble | Kernel version, privileged DaemonSet, migration from vpc-cni/Calico |
| Overlay (VXLAN) | Works anywhere | MTU, encapsulation CPU |
| Native routing / ENI | Performance, cloud-native IPs | IP exhaustion, routing table size, IPv6 ENI still beta in Cilium 1.20 |
| Gateway API | Portable, role-oriented, L4+L7 | Controller choice; annotation-to-Route rewrite |
| Ambient mesh | Cheap L4 mTLS, no sidecar upgrades | New failure domain (ztunnel); L7 is opt-in extra hops |
| Sidecar mesh | Maximum L7 fidelity | Memory, rolling upgrades, init-container races |
| Cilium-only mesh | One agent | Weaker L7 ecosystem than Istio; mTLS beta |

## Gotchas

1. **ingress-nginx snippets were a security incident class.** Gateway API implementations that re-introduce “raw config snippets” recreate IngressNightmare-class bugs. Prefer supported Route filters and implementation Policy CRDs.
2. **Cilium `policy-default-local-cluster`.** In Cluster Mesh, NetworkPolicies that select `cluster` entities can accidentally allow remote-cluster endpoints. Cilium 1.20 adds a `cluster-mesh` entity and a Helm flag `clustermesh.policyDefaultLocalCluster` — set it **on** unless you intend mesh-wide allow.
3. **Gateway listener `allowedRoutes`.** A Gateway that allows all namespaces is the new `Ingress class: nginx` with cluster-admin semantics. Bind listeners to the namespaces that should share that VIP.
4. **BackendTLSPolicy.** GA since Gateway API 1.4, but implementations vary. Without it, HTTPS to the Pod is often cleartext after the Gateway. For PCI, terminate *or* re-encrypt on purpose; do not leave it accidental.
5. **Istio ambient + `hostNetwork` / CNI chaining.** ztunnel relies on the Istio CNI to redirect traffic. Host-network Pods and some CNI chaining modes bypass it. Test kube-system and node-local agents explicitly.
6. **Envoy CVEs still exist — and ambient is now part of the attack surface.** Ambient reduces *how many* Envoys you run, not *whether* you patch them; ISTIO-SECURITY-2026-007 (15 October 2026) added an istiod crash reachable from ambient mode (a ServiceEntry claiming an IP-addressed waypoint's address, CVSS 7.7) and an AuthorizationPolicy method-case bypass over HTTP/2 (CVSS 7.4). Five security batches in eleven weeks makes Istio a monthly-patch dependency: track the bulletins and plan the patch window. [ISTIO-SECURITY-2026-010](https://istio.io/latest/news/security/istio-security-2026-010/) (2 December 2026, five HIGH) puts ambient squarely in scope — an unauthenticated istiod crash (CVSS 8.6) and a ztunnel AuthorizationPolicy `trustDomains` gap.
7. **kube-proxy nftables.** Kubernetes is steering toward nftables; 1.37 improved netlink-based nftables performance and added localhost NodePort for nftables (alpha). [SIG Network scheduled the **IPVS backend for removal in 1.40**](https://kubernetes.io/blog/2026/11/16/ipvs-removal/) (November 2026): nftables now matches IPVS at high Service counts, supports Services on all endpoints, and shed the `nf_conntrack`/`xt_owner` module dependencies of the early implementation. IPVS has logged a deprecation warning since 1.35 — if you still run it, migrate to nftables (default since 1.33) before the 1.40 line. Cilium’s kube-proxy replacement makes this mostly irrelevant — unless you disabled it.
8. **Source IP.** `externalTrafficPolicy: Local` plus Gateway API plus Cilium requires reading Cilium’s source-IP visibility docs. Health-check NodePorts and `PreferSameZone` Services interact.

## A concrete default for this repo

For the kind playground: Cilium (or kind’s default CNI) + a Gateway API CRD install is enough.

For the production payments scenario:

1. Cilium as CNI with kube-proxy replacement, Hubble, and CiliumNetworkPolicy default-deny in PCI namespaces.
2. Gateway API via Cilium *or* a dedicated controller (kgateway / Istio gateway) — one, not both, for the same GatewayClass.
3. No mesh until mTLS between `payments-api` and `ledger` is a documented control. Then Istio ambient L4, waypoints only on those two Services.
4. Migrate any leftover Ingress objects with Cilium’s [Ingress-to-Gateway guides](https://docs.cilium.io/en/stable/network/servicemesh/ingress-to-gateway/ingress-to-gateway/).

## Sources

- [Cilium documentation](https://docs.cilium.io/)
- [Cilium service mesh](https://docs.cilium.io/en/stable/network/servicemesh/)
- [Gateway API docs](https://gateway-api.sigs.k8s.io/)
- [Gateway API v1.6: TCPRoute and UDPRoute graduate to Standard](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/)
- [Gateway API v1.4](https://kubernetes.io/blog/2025/11/06/gateway-api-v1-4/)
- [Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Istio ambient GA (1.24)](https://www.cncf.io/blog/2024/11/07/fast-secure-and-simple-istios-ambient-mode-reaches-general-availability-in-v1-24/)
- [Istio 1.29 announcement](https://istio.io/latest/news/releases/1.29.x/announcing-1.29/)
- [Istio 1.31.0 announcement](https://istio.io/latest/news/releases/1.31.x/announcing-1.31/)
- [GAMMA](https://gateway-api.sigs.k8s.io/mesh/)
