# What's new in Kubernetes architecture

A dated, cited changelog of developments that materially change how production
Kubernetes clusters are built. Each entry points at the primary source; the
deep-dive for that layer (and, where warranted, a fintech-payments ADR) is
updated in the same commit. Entries are appended newest-first.

## 2026-12-14 — Two High Kubernetes CVEs (apiserver JSONPath RCE, GC service-account token disclosure); K8s 1.38.0-rc.1; Kueue↔Karpenter CapacityBuffers; Argo CD 3.6.6 + Helm 4.3.3 $ref breakage; kube-proxy IPVS removal scheduled for 1.40 (backfill)

- **Kubernetes disclosed two High control-plane CVEs on 8 December** and
  shipped security patch releases **v1.37.4 / v1.36.8 / v1.35.12** (plus
  client-go v0.37.4 / v0.36.8 / v0.35.12) in the early hours of 9 December
  ([v1.37.4 changelog](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md),
  [release v1.37.4](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.4)).
  This is the largest K8s security event since the October round:
  - **CVE-2026-124275 — kube-apiserver remote code execution via data race**
    ([issue #144789](https://github.com/kubernetes/kubernetes/issues/144789),
    CVSS 8.0, High): an authenticated user who can create or update a
    CustomResourceDefinition and read its custom resources can execute
    arbitrary code as the kube-apiserver process. The trigger is a
    `additionalPrinterColumns[].jsonPath` that uses the JSONPath `range`
    keyword; the parsed template is shared across goroutines and races. RCE
    is confirmed and depends on the exact binary/CPU architecture; any build
    can be crashed instead (DoS). The affected code has been present since
    **v1.11**. Components that share a parsed `client-go/util/jsonpath`
    template across goroutines must also update client-go. Until you can
    patch, reject CRDs whose printer columns use `range` with the
    ValidatingAdmissionPolicy in the advisory.
  - **CVE-2026-126533 — crafted owner references can disclose the garbage
    collector's service account token** ([issue #144790](https://github.com/kubernetes/kubernetes/issues/144790),
    CVSS 8.8, High): an authenticated user who can create resources and
    control Services, Pods, or Nodes can craft an `ownerReference` whose name
    redirects the garbage collector's owner lookup to the **pods, services,
    or nodes proxy subresource** — a same-cluster SSRF into the GC's own
    service account token. The garbage collector can get, list, watch,
    update, patch, and delete **any resource in the cluster, including
    Secrets in every namespace**, so token theft is cluster-admin
    equivalent. Setting owner references needs no permission beyond creating
    the object. **kubeadm clusters are affected by default** (they run
    kube-controller-manager with `--use-service-account-credentials=true`);
    only client-cert-auth controllers or API-server-only network egress
    change exposure. Present since **v1.12** (client-go since v0.16). The
    fixes: the client-go metadata client now rejects names/namespaces that
    are not valid path segments and the garbage collector **no longer
    follows redirects**; pre-patch mitigation is the advisory's
    ValidatingAdmissionPolicy rejecting ownerReference names containing `/`,
    `%`, or equal to `.`/`..` (deploy with `Audit`/`Warn` first — legitimate
    owner refs never look like that). See [security.md](security.md) and
    ADR [0014](../scenarios/fintech-payments/decisions/0014-ownerrefs-and-crd-printer-columns.md).
  - The patch releases also fix a **DRA admin-access bug** (a 1.34
    regression where a ResourceClaim with admin access blocked later
    non-admin claims for the same device in one pod) and bump
    golang.org/x/net and x/text for CVE-2026-78663 / CVE-2026-78661 /
    CVE-2026-97045.
- **Kubernetes v1.38.0-rc.1** (9 December, [GitHub release](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1)):
  dependency bumps only since rc.0 (OpenTelemetry Go v1.48.0, grpc-gateway
  v2.34.0, x/crypto v0.59.0) — no new features or urgent upgrade notes. GA
  remains **16 December**.
- **Kueue now does capacity-aware admission against Karpenter —
  CapacityBuffers** (8 December, [Kubernetes blog](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/),
  Jigisha Patil, Amazon): Kueue v0.21 adds an alpha **CapacityBuffer
  admission check** that closes the gap where Kueue could admit a job
  before Karpenter had nodes for it. Karpenter never implemented
  ProvisioningRequest (the Cluster Autoscaler mechanism Kueue already used),
  so on Karpenter-scaled clusters admitted Pods sat Pending and **held quota
  other workloads could have used** — and distributed-training workers
  idled on expensive accelerators waiting for peers' nodes. Now: Kueue
  reserves quota, creates a `CapacityBuffer` (alpha API, **Karpenter
  v1.14+** with its `CapacityBuffer` feature gate), Karpenter provisions
  until it reports room, and only then does Kueue admit; on
  `timeoutSeconds` expiry Kueue releases quota, requeues, and retries. Setup
  is a `CapacityBufferConfig` (managed resources like `nvidia.com/gpu` +
  timeout) + AdmissionCheck + ClusterQueue reference. The pattern to absorb:
  **quota is a budget, not capacity** — with node elasticity, admission must
  be gated on provisioned capacity, not just fair-share accounting. See
  [ai-ml-workloads.md](ai-ml-workloads.md). Kueue v0.21.1 (10 December,
  [release notes](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.21.1))
  fixed a Helm `--reuse-values` bug that kept stale image tags across
  upgrades.
- **Argo CD v3.6.6** (10 December, [release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.6);
  backports v3.5.12 / v3.4.18 on 9 December): **v3.6.5 was tagged but never
  published** — its release build failed because a pinned Go base image
  lacked `linux/ppc64le`; 3.6.6 supersedes it and carries all planned 3.6.5
  changes. The operational headline: the bundled Helm moves 4.3.2 → **4.3.3**,
  the security release for [GHSA-93vf-7wpc-3qjq](https://github.com/helm/helm/security/advisories/GHSA-93vf-7wpc-3qjq)
  (memory exhaustion + limited blind SSRF via schema `$ref` resolution,
  6 December). Helm now **refuses every `http://`, `https://`, and
  `file://` `$ref` in `values.schema.json`**, including subchart schemas —
  apps rendering charts that use external schema refs fail manifest
  generation with `external schema $ref resolution is not supported`. Fix
  the chart, or set `spec.source.helm.skipSchemaValidation: true` on the
  Application (disables *all* schema validation; Helm offers no partial
  opt-out). Also fixed: gitops-engine no longer copies the whole cluster
  cache in `GetManagedLiveObjs`, appset negative `maxUpdate` handling, and
  two-level cache TTL refresh. Audit your chart repos for external schema
  refs before upgrading to 3.6.6 (or Helm ≥ 4.3.3 generally). See
  [gitops-and-delivery.md](gitops-and-delivery.md).
- **Backfill — SIG Network schedules kube-proxy IPVS removal for
  Kubernetes 1.40** (16 November, [Kubernetes blog](https://kubernetes.io/blog/2026/11/16/ipvs-removal/),
  Dan Winship): IPVS mode was deprecated in 1.35 and now has a removal date.
  SIG Network's rationale: kube-proxy nftables now matches IPVS on
  performance at high Service counts, supports services on all endpoints,
  and no longer depends on `nf_conntrack`/`xt_owner` kernel modules the way
  early nftables mode did. If you run kube-proxy IPVS (it logs a
  deprecation warning), plan the migration to **nftables** (default since
  1.33) before the 1.40 line, or move the service datapath into Cilium's
  kube-proxy replacement. See [networking.md](networking.md).
- Minor: **vCluster v0.39.0-alpha.1** (11 December, [release notes](https://github.com/loft-sh/vcluster/releases/tag/v0.39.0-alpha.1))
  deprecates the **Istio integration**, removes shared-secret support from
  platform commands, bumps the minimum platform version to v5.0.0, and adds
  opt-in CoreDNS autoscaling; it also carries fixes for kubelet-proxy path
  validation and syncer leader-election (extra control-plane pods can no
  longer delete data).

## 2026-12-07 — Istio 1.32.1 security batch (5 HIGH: unauthenticated istiod DoS, SAN smuggling); K8s v1.38.0-rc.0; Argo CD 3.6.4; Karpenter v1.15.2; Cilium 1.21 pre.5; Kyverno 1.20 backfill

- **Istio 1.32.1 — ISTIO-SECURITY-2026-010** (2 December,
  [announcement](https://istio.io/latest/news/releases/1.32.x/announcing-1.32.1/),
  [advisory](https://istio.io/latest/news/security/istio-security-2026-010/);
  backports **1.31.5 / 1.30.9**): five HIGH and two MODERATE CVEs — the fifth
  security batch in eleven weeks on the 1.31→1.32 line. The standouts:
  - **Unauthenticated, repeatable mesh-wide DoS**
    ([GHSA-r567-vfff-9c27](https://github.com/istio/istio/security/advisories/GHSA-r567-vfff-9c27),
    CVSS 8.6): an xDS NACK for a type the stream never subscribed to made
    istiod dereference a nil watched resource and exit. No credentials are
    needed on port 15010, and repeating the request kept the control plane
    down — config distribution, certificate issuance, and the injection and
    validation webhooks, mesh-wide. Both state-of-the-world and delta ADS
    paths are fixed.
  - **SAN smuggling → cross-namespace key disclosure**
    ([GHSA-jjv7-h974-mjch](https://github.com/istio/istio/security/advisories/GHSA-jjv7-h974-mjch),
    CVSS 8.2): with an external signer that copies CSR SANs into the issued
    certificate, a mis-encoded SAN let a workload obtain a certificate
    carrying its real identity plus a second identity; istiod authenticated
    it as that other service account — potentially exposing another
    namespace's TLS private key through SDS, and in the documented istio-csr
    layout, the mesh CA signing key. Reported by Dave Aitel, OpenAI Security
    Research. SAN parsing is now strict and istiod takes peer identity only
    from the URI SANs of the verified certificate.
  - Also: a namespace-scoped user can **crash-loop istiod** via the
    `gateway.networking.k8s.io/gateway-name` label or a cross-namespace TLS
    secret when `PILOT_ENABLE_GATEWAY_API=false`
    ([GHSA-vwc3-94w5-r373](https://github.com/istio/istio/security/advisories/GHSA-vwc3-94w5-r373),
    7.7); unbounded **JWKS/OIDC discovery responses** could OOM istiod, now
    capped by `PILOT_JWKS_RESOLVER_MAX_RESPONSE_BYTES` (default 1 MiB)
    ([GHSA-7vw6-2xxx-fch6](https://github.com/istio/istio/security/advisories/GHSA-7vw6-2xxx-fch6),
    7.7); an endpoint-less DNS ServiceEntry in a waypoint namespace crashed
    istiod
    ([GHSA-g435-phf9-7g5m](https://github.com/istio/istio/security/advisories/GHSA-g435-phf9-7g5m),
    7.7); **ambient ztunnel ignored `trustDomains`/`notTrustDomains` and
    `source.trustDomain` in AuthorizationPolicy** — DENY could fail to apply
    and ALLOW could admit identities it meant to exclude
    ([GHSA-2crx-44xc-8wq7](https://github.com/istio/istio/security/advisories/GHSA-2crx-44xc-8wq7),
    6.8; review such policies before upgrading — where ztunnel cannot
    enforce the restriction, ALLOW rules are omitted and DENY rules can deny
    more traffic, including all traffic in scope); reserved
    `internal.istio.io/gateway-semantics` / `internal.istio.io/service-account-name`
    annotations are now rejected
    ([GHSA-94hp-7c48-x2x3](https://github.com/istio/istio/security/advisories/GHSA-94hp-7c48-x2x3),
    6.4); plus a trusted-node (CA) impersonation fix across SPIFFE trust
    domains. Istio also moved its bundled Gateway API to **1.7.0**. Ambient
    is now squarely inside the CVE attack surface. See
    [networking.md](networking.md).
- **Kubernetes v1.38.0-rc.0** (3 December,
  [GitHub release](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.0),
  built with **Go 1.27.4**): the full 1.38 changelog is now public; GA stays
  16 December. New since the sneak peek:
  - **`pods/dynamic` subresource** behind the `DynamicContainers` alpha gate
    ([#143715](https://github.com/kubernetes/kubernetes/pull/143715)) — add
    and remove *regular* containers on running Pods — plus
    `DynamicNodeLocalEphemeralVolumes`
    ([#143709](https://github.com/kubernetes/kubernetes/pull/143709)) for
    adding/removing `emptyDir`/`configMap`/`secret`/`projected`/`image`
    volumes. Update permission is **not** in the default admin/edit/view
    roles and must be granted explicitly.
  - **`WorkloadControlledSwap` alpha**
    ([#142885](https://github.com/kubernetes/kubernetes/pull/142885)): Pods
    declare `resources.limits.swap` at container/pod level and swap limits
    change in place via the pod `resize` subresource.
  - A new **`kubernetes.io/service-serving` signer**
    ([#139409](https://github.com/kubernetes/kubernetes/pull/139409),
    `KubeServingCertificatesSigner`): automatic serving certificates for
    Pods, webhooks, and APIServices.
  - **Workload-aware scheduling for Deployments** via `.spec.scheduling`
    ([#143235](https://github.com/kubernetes/kubernetes/pull/143235),
    `WorkloadWithDeployment`, off by default): gang scheduling, topology
    constraints, disruption modes, and shared resource claims without
    leaving the Deployment API.
  - DRA keeps compounding: **`DRASharedConsumableCapacity`**
    ([#140084](https://github.com/kubernetes/kubernetes/pull/140084)) and
    **`DRAExtendedResourceCapacity`**
    ([#143779](https://github.com/kubernetes/kubernetes/pull/143779))
    alphas.
  - **`InPlacePodVerticalScalingSchedulerPreemption` → beta, on by
    default**.
  - More alphas: per-pod PID limits
    ([#139277](https://github.com/kubernetes/kubernetes/pull/139277)),
    `spec.podNetwork: Isolated` (`NetworkIsolatedPods`,
    [#143280](https://github.com/kubernetes/kubernetes/pull/143280)),
    soft/hard NodeMemoryReservationPolicy
    ([#142854](https://github.com/kubernetes/kubernetes/pull/142854)),
    `CSIControllerGetNodeInfo`
    ([#142693](https://github.com/kubernetes/kubernetes/pull/142693)),
    CgroupOptions mounts
    ([#137568](https://github.com/kubernetes/kubernetes/pull/137568)),
    named PodFailurePolicy rules
    ([#142913](https://github.com/kubernetes/kubernetes/pull/142913)), and
    in-process CEL authorization conditions
    ([#143024](https://github.com/kubernetes/kubernetes/pull/143024)).
  - **Urgent upgrade notes**: on Windows, kubelet `*_working_set_bytes`
    metrics now report committed memory — dashboards, alerts, and
    memory-based autoscaling will shift
    ([#144030](https://github.com/kubernetes/kubernetes/pull/144030));
    admission-webhook metrics are promoted to beta under new `_total` names
    ([#143357](https://github.com/kubernetes/kubernetes/pull/143357)). See
    [control-plane-and-node-lifecycle.md](control-plane-and-node-lifecycle.md).
- **Argo CD v3.6.4** (2 December,
  [release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.4)):
  bugfix batch with one breaking change — resources filtered out by
  `resource.selectors` are now **excluded from the application's target
  resources**
  ([#31338](https://github.com/argoproj/argo-cd/pull/31338), cherry-pick of
  [#31225](https://github.com/argoproj/argo-cd/pull/31225)). Next cycle:
  **v3.7 RC1 on 15 December, GA 2 February 2027**
  ([release process](https://argo-cd.readthedocs.io/en/latest/developer-guide/release-process-and-cadence/)).
  See [gitops-and-delivery.md](gitops-and-delivery.md).
- **Karpenter v1.15.2 + v1.14.4** (4 December,
  [release](https://github.com/kubernetes-sigs/karpenter/releases/tag/v1.15.2)):
  disruption fix — a node is only treated as empty (and eligible for
  consolidation) when it has **no reschedulable pods** (backport of
  [#3695](https://github.com/kubernetes-sigs/karpenter/pull/3695)). For the
  AWS provider, `volumeSizeExpression` in EC2NodeClass block-device mappings
  merged 3 December
  ([#9746](https://github.com/aws/karpenter-provider-aws/pull/9746)) for
  the next minor. See
  [control-plane-and-node-lifecycle.md](control-plane-and-node-lifecycle.md).
- **Cilium v1.21.0-pre.5** (3 December,
  [release](https://github.com/cilium/cilium/releases/tag/v1.21.0-pre.5)):
  Kubernetes **ClusterNetworkPolicy** support and operator CRD installation
  now **on by default**
  ([#49500](https://github.com/cilium/cilium/pull/49500)); AWS ENI IPAM can
  opt into **ENA Express** (`eni-ena-express`)
  ([#49618](https://github.com/cilium/cilium/pull/49618)). Still
  pre-release; 1.21 GA targeted early February 2027. See
  [networking.md](networking.md).
- **vCluster v0.37.8** (1 December,
  [release](https://github.com/loft-sh/vcluster/releases/tag/v0.37.8)):
  kubelet-proxy hardening (rejects unvalidated node-proxy path segments),
  Helm v4.3.2 in the CLI image, opt-in CoreDNS autoscaling. Note: **v0.37
  reaches end-of-support 8 December 2026** per the
  [lifecycle policy](https://www.vcluster.com/docs/vcluster/manage/upgrade/supported_versions)
  — plan the upgrade.
- **Kyverno v1.20 (backfill; 12 November,
  [announcement](https://nirmata.com/2026/11/12/announcing-kyverno-1-20/))**:
  a breaking, migration-required release the 2026-11-16 sweep missed.
  **Every policy now runs on the CEL engine** — the legacy `kyverno.io`
  engine is gone and `ClusterPolicy`, `Policy`, `CleanupPolicy`,
  `ClusterCleanupPolicy`, and legacy `PolicyException` **no longer execute**
  in any controller or the CLI. Upgrading without migrating leaves legacy
  policies stored (frozen schemas, protected from Helm prune) but
  **unenforced**, and creating/editing them is blocked — run `kyverno
  migrate` first (ValidatingPolicy / MutatingPolicy / GeneratingPolicy /
  ImageValidatingPolicy / DeletingPolicy). Also new: verification of images
  signed with **private Sigstore or GitHub attestations**, `kyverno apply
  --explain`, OCI policy bundles, exceptions with expiry + compensating
  controls, and JSON-mode MutatingPolicy for Terraform plans. See
  [security.md](security.md).
- **Production lesson: OpenTelemetry + eBPF at scale** (2 December,
  [CNCF blog](https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/),
  STCLab SRE): (1) **label your metric writers** — multiple gateway-Collector
  replicas writing the same cumulative counter series without a
  distinguishing label made Prometheus `rate()` read the interleaving as
  repeated resets (a service graph claiming 6,801 rps vs an app-measured
  26.2; fixed with a stable per-StatefulSet-pod writer label); (2) **build
  service-graph/RED metrics *before* tail sampling** — post-sampling metrics
  describe kept traces, not served traffic (they split the gateway into a
  pre-sampling metrics pipeline and a post-sampling export pipeline); (3)
  **measure eBPF inside the app's cgroup** — OpenTelemetry eBPF
  Instrumentation cost +25% CPU at ~2,400 req/s (41.6→51.8 µs), about
  two-thirds from W3C traceparent header tracking, and sampling does not
  help because probes run on every request, while Hubble's always-on L3/L4
  stayed cheap. Cardinality audit bonus: one span-metrics dimension (full
  object-storage URLs) created 58,844 series — 20% of all active series;
  the route label cut it to ~1,200 and a day of cleanup removed 35% of
  active series. See [networking.md](networking.md).

## 2026-11-30 — K8s 1.37.3 patch round; Argo CD 3.6.3 security batch (4 HIGH); Kueue v0.21 GA (v1beta1 removed); Argo CD sync-window/self-heal race post-mortem

- **Kubernetes November patch round: v1.37.3 / v1.36.7 / v1.35.11** (25
  November, [tags](https://github.com/kubernetes/kubernetes/tags)): rebuilt
  with **Go 1.26.11**; a bugfix-only round, no new CVEs. Notable fixes: a
  scheduler crash when a Pod was rapidly deleted and recreated under the same
  name; kube-proxy missing the initial Node zone on informer replay
  (topology-aware routing picked the wrong zone until restart); kubelet
  failing to re-register CSINode objects after fast node recreation (CSI
  volumes would not attach); KCM/kubelet crash on inline vSphere volumes;
  kubeadm `upgrade plan` panic, a swallowed missing-CA error, and an etcd
  data-directory rollback fix; and a NativeHistograms regression that dropped
  classic histogram buckets. Kubernetes 1.38 stays on schedule: docs freeze
  3–4 December, **GA 16 December**
  ([schedule](https://www.kubernetes.dev/resources/release/)).
- **Argo CD v3.6.3 security batch** (24 November,
  [release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)): four
  HIGH fixes — an **unauthenticated request crashes the API server**
  ([GHSA-w7rw-fg89-2cjf](https://github.com/argoproj/argo-cd/security/advisories/GHSA-w7rw-fg89-2cjf)),
  repository create-with-upsert **overwrites an existing repository without
  update permission**
  ([GHSA-mfgm-4p7x-3ccr](https://github.com/argoproj/argo-cd/security/advisories/GHSA-mfgm-4p7x-3ccr)),
  the **ApplicationSet delete API ignores allowed ApplicationSet namespaces**
  ([GHSA-rvmf-gjc9-wjgq](https://github.com/argoproj/argo-cd/security/advisories/GHSA-rvmf-gjc9-wjgq)),
  and stored XSS via the Helm chart home link
  ([GHSA-rxm8-qc6h-3c8h](https://github.com/argoproj/argo-cd/security/advisories/GHSA-rxm8-qc6h-3c8h));
  plus three MODERATE, including a Bitbucket Cloud webhook leaking stored
  repository credentials to a host taken from the payload
  ([GHSA-q4f6-wc8m-r246](https://github.com/argoproj/argo-cd/security/advisories/GHSA-q4f6-wc8m-r246))
  and Helm release-name template evaluation disclosing repo-server
  environment variables
  ([GHSA-v2hj-322q-6cg4](https://github.com/argoproj/argo-cd/security/advisories/GHSA-v2hj-322q-6cg4)).
  Backports: **v3.5.9 / v3.4.15**. That is two emergency-class Argo CD
  batches in eight weeks; the repo-server remains the crown jewel. See
  [gitops-and-delivery.md](gitops-and-delivery.md).
- **Argo CD post-mortem: "sync succeeded" while the migration never ran**
  (backfill; 20 November, [CNCF blog](https://www.cncf.io/blog/2026/11/20/when-a-sync-window-closes-how-argo-cd-self-heal-skipped-the-migration-hook/)).
  Sync windows + self-heal + Sync hooks form a race that opens at every
  window close: nothing announces the close, so whichever refresh wins
  decides the outcome. An object-change (level-1) refresh reuses the
  already-bumped `status.sync.revision`, compares it against itself, sees
  "no changes", and — with self-heal on — deploys the new commit as **drift
  healing, which never runs hooks**. Reproduced 5 of 6 attempts in a lab; in
  production, 2 of 5 regional Applications ran new code against the old
  schema for ~40 minutes while showing Synced/Healthy. Guidance: make the
  schema migration part of the desired state (initContainer/Job in the
  manifest) so every sync path applies it, or disable self-heal on
  migration-carrying apps. See [gitops-and-delivery.md](gitops-and-delivery.md).
- **Kueue v0.21.0 is GA** (30 November,
  [release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.21.0)):
  the rc.1 gates are now default-on — `KueueDRAIntegrationPrioritizedList`
  and consumable-capacity quota are **beta**, and
  `concurrentAdmissionPolicy.migration.mode` defaults to
  `TryPreferredFlavors`. Action-required before upgrading: the **v1beta1 API
  is removed** (run `hack/migrate-to-v1beta2.sh` first),
  `MultiKueueManagerQuotaAutomation` is gone (replaced by a
  DynamicQuotaOrchestration capacity provider), duplicate DRA
  counter/capacity sources in `deviceClassMappings` now fail startup, and
  `kueuectl` rejects borrow-only flavors without a zero nominal quota. New
  beta (on by default): `FairSharingPreemptWithinClusterQueueFallback`. See
  [ai-ml-workloads.md](ai-ml-workloads.md).
- **Istio Ambient Multi-Network GA + Traffic Extension API** (backfill;
  announced at KubeCon NA, 10 November, [CNCF blog](https://www.cncf.io/blog/2026/11/10/istio-enables-global-availability-for-all-workloads-traditional-agentic-and-beyond/)):
  ambient multi-network — one mesh spanning clusters across networks,
  regions, and clouds for active-active workloads — is **generally
  available**, with new **sidecar-to-Ambient migration** support and a
  **Traffic Extension API** for customizing traffic with Lua/Wasm without
  touching Envoy internals. Project-reported ambient numbers: >60% resource
  utilization improvement, 75% latency reduction. The 1.32 mixed
  east-west gateway (previous entry) remains behind
  `AMBIENT_ENABLE_MULTI_NETWORK`. See [networking.md](networking.md).
- **Velero v1.18.5** (30 November,
  [release](https://github.com/velero-io/velero/releases/tag/v1.18.5)):
  maintenance on the 1.18 fallback line — VolumeGroupSnapshot API version
  auto-detection (v1/v1beta2/v1beta1) at runtime so VGS backup/restore works
  across clusters serving different versions, deferred VGS cleanup until
  backup finalization, a guard against tampered PVB data from backup storage
  locations, and a base-image bump fixing OpenSSL CVEs. The 1.18 line stays
  the safe fallback while 1.19's block mover matures.
- **MCP servers for Kubernetes are a live CVE surface** (backfill):
  `mcp-server-kubernetes` shipped a DNS-rebinding fix — the SSE transport did
  not validate the Host header
  ([GHSA-9j3p-gvw3-h8r8](https://github.com/flux159/mcp-server-kubernetes/security/advisories/GHSA-9j3p-gvw3-h8r8),
  reported as CVE-2026-102735, advisory 29 September, fixed in 4.0.8) — with
  follow-on argument-injection fixes through **v4.2.x** (October–November;
  current v4.2.3, 13 November). Combined with the earlier flag-injection
  bearer-token exfiltration advisories, the pattern is settled: every MCP
  tool that wraps kubectl/helm widens the blast radius of the agent's
  ServiceAccount. Pin MCP servers to scoped tokens and tool allowlists — the
  "secure agent runtime" theme from KubeCon is already a patch treadmill.
  See [security.md](security.md).

## 2026-11-23 — K8s 1.38 sneak peek (kubelet cgroup-driver breaking change, DRA partitionable stable); Velero 1.19 GA; KubeCon NA wrap-up (KubeVirt + NATS graduate)

- **Kubernetes v1.38 Sneak Peek published today**
  ([blog](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)) —
  the first official look at the 1.38 change set (GA 16 December; code/test
  freeze passed 16–17 November). Changes to plan for:
  - **Breaking: kubelet requires the container runtime to report its cgroup
    driver** via the CRI RuntimeConfig RPC
    ([KEP-4033](https://kep.k8s.io/4033)). The `cgroupDriver` kubelet config
    field is deprecated **and rejected** unless the temporary
    `LegacyCgroupDriverFallback` feature gate re-activates the legacy path;
    kubeadm stops defaulting `cgroupDriver: systemd` and its preflight errors
    on runtimes without the RPC. The runtime must be up before the kubelet
    starts. Refresh node images with older runtimes before upgrading.
  - **Pod-level resources graduate to stable**
    ([KEP-2837](https://kep.k8s.io/2837)) — with a swap behavior change on
    Linux cgroup v2 `LimitedSwap` nodes: swap limits are now derived from
    *pod-level* memory settings, so a Pod whose pod-level request equals its
    limit gets **no swap**, even if individual containers set a lower request.
  - **DRA partitionable devices graduate to stable**
    ([KEP-4815](https://kep.k8s.io/4815)): `DRAPartitionableDevices` locks on —
    drivers can advertise a GPU both whole and partitioned, and the scheduler
    allocates only combinations that fit the physical device. See
    [ai-ml-workloads.md](ai-ml-workloads.md).
  - **EvictionRequest API (alpha)** ([KEP-4563](https://kep.k8s.io/4563)):
    coordinated eviction — a controller creates an EvictionRequest, per-Pod
    *responders* run application-specific preparation (flush, migrate, clean
    up) before termination, and Kubernetes falls back to PDB-respecting
    API-initiated eviction when responders are absent or fail. PDBs are not
    replaced.
  - Also: **kuberc graduates to stable** ([KEP-3104](https://kep.k8s.io/3104))
    and the `name` alias in credential-plugin allowlist entries is dropped
    (use `command`); the `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` /
    `KUBECTL_PORT_FORWARD_WEBSOCKETS` opt-out variables are removed
    (WebSockets first, SPDY fallback, [KEP-4006](https://kep.k8s.io/4006));
    cgroup v1 support gets a formal removal warning
    ([KEP-5573](https://kep.k8s.io/5573)); and admission webhooks have not
    received TokenReview/SelfSubjectReview/SubjectAccessReview/etc. requests
    since 1.37 ([KEP-5793](https://kep.k8s.io/5793)). See
    [control-plane-and-node-lifecycle.md](control-plane-and-node-lifecycle.md).
- **Velero v1.19.0 is GA** (23 November,
  [release](https://github.com/velero-io/velero/releases/tag/v1.19.0)): the
  rc.1 feature set is now stable — **block data mover** (`velero-block`,
  CBT-aware incremental backup and restore for filesystem *and* block
  volumes), **volume data in-place restore** (full + incremental +
  clone-and-restore from snapshot), **fine-grained ResourcePolicy filters**,
  namespace selection by label, and a new **global volume policy** ConfigMap
  for default volume backup rules. See
  [multi-cluster-and-resilience.md](multi-cluster-and-resilience.md).
- **KubeCon NA 2026 wrap-up** — announcements from the 9–12 November event
  that the previous entries missed:
  - **KubeVirt graduated from the CNCF** (10 November,
    [announcement](https://www.cncf.io/announcements/2026/11/10/cloud-native-computing-foundation-announces-kubevirt-graduation/)).
    **NATS also graduated**
    ([announcement](https://www.cncf.io/announcements/2026/11/10/cncf-announces-nats-graduation-solidifying-a-production-ready-foundation-for-messaging-across-cloud-and-edge/)) —
    the messaging/streaming fabric widely used for agent and edge
    communication is now a graduated standard.
  - **CloudNativePG reached incubation** (TOC vote 2 November,
    [announcement](https://www.cncf.io/blog/2026/11/10/cloudnativepg-becomes-a-cncf-incubating-project/)),
    alongside K8gb, Meshery, and Open Cluster Management; **HAMi advanced to
    incubation** for shared/heterogeneous accelerator scheduling.
  - New sandbox projects: **Agent Substrate** (zero-trust runtime for AI
    agents on Kubernetes), **OpenShell** (NVIDIA-spearheaded agent-runtime
    governance: which resources agents can access, where inference requests
    route), **llm-d** (distributed LLM inference, now at 1.0), and **OpenRL**
    (Kubernetes-native reinforcement-learning orchestration) — the "secure
    agent runtime" layer the identity/attribution theme of KubeCon predicted.
    The Kubernetes AI Conformance Program passed **40 certified platforms**
    ([CNCF milestones](https://www.cncf.io/announcements/2026/11/10/cncf-hits-major-milestones-with-global-community-growth-record-industry-investment-and-a-new-generation-of-projects-to-build-ai-systems-in-production/)).
- **KubeVirt v1.10.0 GA** (18 November,
  [changelog](https://kubevirt.io/2026/changelog-v1.10.0.html)): promotion of
  rc.1 — `IncrementalBackup` beta with the `backup.kubevirt.io/v1beta1` API,
  offline incremental backup. Operator caveat: `kubevirt-operator.yaml` now
  exceeds the **256 KiB annotation limit**, so install/update with
  `kubectl apply --server-side`, not client-side apply.
- **Karpenter AWS provider v1.15.3 — Action Required** (20 November,
  [release](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.3)):
  `EC2NodeClass` selector terms with an empty `tags` map, `name`, or
  `ssmParameter` are now **ignored**; a NodeClass whose terms are all empty
  becomes `NotReady` until fixed (nodes launched from it are *not* replaced
  automatically — fix the NodeClass, then replace them). Audit NodeClasses
  before upgrading. The same change landed in the LTS lines **v1.14.4** and
  **v1.9.4**.
- **ingress-nginx CVE-2026-116472** (backfill; advisory published 5 November
  on the Kubernetes discuss forum
  ([advisory](https://discuss.kubernetes.io/t/security-advisory-cve-2026-116472-ingress-nginx-mirror-target-self-dos/35554))):
  a user who can create Ingresses can DoS the ingress-nginx data plane or
  redirect other Ingresses' traffic via the `mirror-target` annotation.
  Kubernetes **will not issue a fix** — ingress-nginx maintenance ended March
  2026, making this the first unfixed CVE in the retired controller (exactly
  the scenario this repo's networking guidance warns about). SUSE ships a fix
  in its fork (1.15.2-prime1); mitigations: admission control rejecting the
  annotation, or `annotations-risk-level: Medium|Low`. See
  [networking.md](networking.md).
- **Tetragon v1.8.0** (backfill; 30 October,
  [release](https://github.com/cilium/tetragon/releases/tag/v1.8.0)): the
  largest release yet (566 PRs). Headlines: **stateful tracing policies**,
  `matchCmdArgs` selectors (filter by individual argv entries),
  caller-function filtering for uprobes, shared-library symbol resolution for
  uprobe overrides, domain-sharded tracing-policy management, tracing-policy
  `nodeSelector`, and kprobe/uprobe validation moved to Kubernetes
  XValidation markers. See [security.md](security.md).
- **Kueue v0.21.0-rc.1** (20 November,
  [release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.21.0-rc.1)):
  `KueueDRAIntegrationPrioritizedList` and consumable-capacity quota promote
  to **beta on by default**; ClusterQueue manifests omitting
  `spec.concurrentAdmissionPolicy.migration.mode` now default to
  `TryPreferredFlavors`. Both DRA gates carry upgrade notes if you disable
  `KueueDRAIntegration`.
- **Patch round:** Cilium **v1.20.5** (17 November) — L7 redirect-ID,
  egress-policy, and multi-pool IPAM bugfix batch; Argo CD **v3.6.2 /
  v3.5.8 / v3.4.14** (18 November), including the CVE-2026-77299 dependency
  fix; Flux **v2.10.1** (20 November) — credential-cache fix so
  ServiceAccount/GCP-provider annotation changes take effect on the next
  reconcile; vCluster **v0.38.0** (17 November, limited-availability) —
  embedded-etcd defrag tuning, syncer keeps unsynced changes, Podman driver
  support. No new Kubernetes patch round: stable lines remain v1.37.2 /
  v1.36.6 / v1.35.10 ([tags](https://github.com/kubernetes/kubernetes/tags)).

## 2026-11-16 — Istio 1.32 GA; Velero 1.19 RC1 (block-level DR); Karpenter DRA coverage expands; K8s 1.38 freezes; KubeCon NA 2026

- **Istio 1.32.0 released 9 November 2026**
  ([announcement](https://istio.io/latest/news/releases/1.32.x/announcing-1.32/)),
  supported on Kubernetes **1.33–1.37**. Headline for ambient adopters:
  **one east-west gateway for mixed meshes** — an `istio-east-west`
  gateway now also serves sidecar multi-network traffic through an
  `AUTO_PASSTHROUGH` listener on port 15443, so a mesh with both
  ambient and sidecar workloads no longer needs a separate east-west
  gateway for sidecars in each cluster (requires
  `AMBIENT_ENABLE_MULTI_NETWORK`). Traffic management: **utilization-based
  load balancing** (DestinationRule `backendUtilization` consuming
  backend-reported ORCA load reports), richer **outlier detection**
  (`outlierDetectionHttpErrorCodes`, `failurePercentageThreshold`), and a
  configurable **`defaultInboundHttpRetryPolicy`** mesh config (`{}`
  disables default inbound retries). Security/API: experimental
  **AuthorizationPolicy targeting Gateway API HTTPRoutes** via
  `targetRefs`, `REQUIRED` JWT rules in RequestAuthentication, mesh-wide
  ProxyConfig with selectors, and `PILOT_DISABLE_SELF_SIGNED_CA`. See
  [networking.md](networking.md).
- **Velero v1.19.0-rc.1 (6 November)**
  ([release](https://github.com/vmware-tanzu/velero/releases/tag/v1.19.0-rc.1)):
  the biggest DR-engineering change since CSI data movement shipped. A
  new **block data mover (`velero-block`)** does block-level backup and
  restore for both filesystem and block volumes, integrating with the
  **Kubernetes CSI Changed Block Tracking (CBT) API** so incremental
  backups transfer only changed blocks. Also new: **volume data in-place
  restore** (full + incremental, including clone-and-restore from a
  snapshot), **fine-grained per-namespace/per-kind filters** via
  `ResourcePolicy` ConfigMaps, and namespace selection by label. It is an
  RC: test in staging and re-run the fintech DR runbook against the new
  mover before 1.19.0 GA. See
  [multi-cluster-and-resilience.md](multi-cluster-and-resilience.md).
- **Karpenter AWS provider v1.15.2 (12 November)**
  ([release](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.2)):
  a DRA-metadata refresh that changes which instance types DRA GPU claims
  can land on. **EFA DRA metadata now covers 302 instance types (up from
  29)**; NVIDIA DRA metadata added for `g7`/`g7e`; the fractional-GPU
  `g6f`/`gr6f` types no longer carry NVIDIA DRA metadata, so Karpenter
  will not pick them for `gpu.nvidia.com` claims. Known issue to avoid:
  an EC2NodeClass AMI alias with a second `@` (e.g. `al2023@latest@foo`)
  passes validation and crash-loops the controller, stopping all
  NodePool provisioning.
- **Kubernetes 1.38 code/test freeze landed 16–17 November** ([release
  schedule](https://www.kubernetes.dev/resources/release/)): the feature
  set is locked; GA remains 16 December. No new patch round since the
  October one — stable-1.37 is still **v1.37.2**, 1.36 →
  **v1.36.6**, 1.35 → **v1.35.10** ([tags](https://github.com/kubernetes/kubernetes/tags)).
  Argo CD cut **v3.6.1** (4 November, UI fixes only: rootpath/basehref and
  sidebar state, [release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.1)).
- **KubeCon NA 2026 (9–12 November, Salt Lake City)** ran its first
  dedicated **AI Inference + Agentic track**
  ([CNCF announcement](https://www.cncf.io/announcements/2026/08/10/cncf-reveals-kubecon-cloudnativecon-north-america-2026-schedule-adds-new-ai-inference-agentic-track/)):
  GPU scheduling, model serving (vLLM/KServe), agentic protocols (MCP,
  Agent Skills, A2A), and AI gateways. The week's theme — "Human Scale,
  Agent Scale" — plus the shared-service-account attribution problem
  ([wrap-up coverage](https://www.techtimes.com/articles/330289/20261109/cncfs-kubecon-north-america-2026-opens-salt-lake-city-why-kubernetes-cannot-tell-which-ai-agent.htm))
  marks **agent identity and attribution as the next architectural gap**:
  many agents share one ServiceAccount credential, so the API server
  cannot attribute an action to a specific agent. Expect identity work
  around agents to be a recurring theme in 2027 designs.
- **KubeVirt v1.10.0-rc.1 (12 November)**
  ([release](https://github.com/kubevirt/kubevirt/releases/tag/v1.10.0-rc.1)):
  `IncrementalBackup` promoted to **beta** with a new
  `backup.kubevirt.io/v1beta1` API and offline incremental backup; CBT
  overlays are now keyed by volume + PVC name. Still an RC — design the
  VM backup path around it, do not ship it to production yet.

## 2026-11-09 — Gateway API v1.7 GA; Argo CD 3.6 GA; K8s 1.38 hits beta.0; Istio ships a fourth security batch

- **Gateway API v1.7.0 is GA** (landed 5–8 November 2026,
  [release](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0)).
  The headline change: **HTTPRoute retries (GEP-1731) are now Standard
  channel** — `retry.codes` / `retry.attempts` in the HTTPRoute rule, with
  `HTTPRouteRetryCodes` and `HTTPRouteRetryConnectionError` graduated
  (`retry.backoff` remains implementation-specific). **TLSRouteMixedMode
  is also Standard** now, `XBackend` gained an `EndpointSelector` type
  that routes to in-cluster Pods by label plus session persistence for
  it, and an experimental `XTelemetryPolicy` (GEP-4768) landed. Also
  fixed: a nil `Group` pointer panic in the conformance helpers. This
  closes out the RC3 line tracked here on 26 October (rc.2 was retired
  over broken release manifests). Production Standard-channel upgrades:
  retries are the feature to plan around; controllers that don't
  implement them yet will surface it via conformance. See
  [networking.md](networking.md).
- **Argo CD v3.6.0 GA on 3 November 2026**, as scheduled
  ([release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.0),
  [blog](https://blog.argoproj.io/argo-cd-v3-6-rc1-is-here-c0b562dc78d1)).
  Headline for production: the **ApplicationSet controller now exposes
  progressive-sync Prometheus metrics** (per-step application status
  gauge, syncs-triggered counter, detection-to-trigger histogram) and
  **new failure conditions** (`ApplicationSetRolloutError`,
  `InvalidRolloutConfig`) so progressive rollouts stop failing silently.
  With progressive sync enabled, the controller now adds a refresh
  annotation to all owned applications and **waits for them to
  reconcile before starting the next step**
  ([upgrade guide](https://argo-cd.readthedocs.io/en/latest/operator-manual/upgrading/3.5-3.6/)).
  Also: SLSA Level 3 provenance on images and binaries. Two upgrade
  caveats: server-side diff / health-event reporting changes can read as
  cluster drift after upgrading from 3.5, and **the 3.3 line is now EOL**
  (supported: 3.4.13 / 3.5.7 / 3.6.0). See
  [gitops-and-delivery.md](gitops-and-delivery.md).
- **Kubernetes 1.38.0-beta.0 shipped** (4–6 November 2026,
  [changelog](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)):
  **gang scheduling (KEP-4671) and workload-aware preemption (KEP-5710)
  are marked stable** — all-or-nothing scheduling for AI/ML and HPC via
  the Workload / PodGroup APIs. **OpenAPIV2LazyBuild** (kube-apiserver
  builds `/openapi/v2` on first request instead of at startup) is beta
  and on by default — a real memory win on clusters that rarely request
  OpenAPI v2. Code/Test Freeze lands 16–17 November, GA 16 December
  ([schedule](https://www.kubernetes.dev/resources/release/)).
- **The October patch round finally landed**: stable-1.37 now resolves
  to **v1.37.2**, stable-1.36 to **v1.36.6**, stable-1.35 to
  **v1.35.10**, and stable-1.34 to **v1.34.13** — the final patch for
  the now-EOL 1.34 line ([patch-releases
  page](https://kubernetes.io/releases/patch-releases/)). k3s has
  already cut a release carrying 1.37.2
  ([k3s releases](https://github.com/k3s-io/k3s/releases)). Do not let
  clusters sit on 1.34.13 thinking it buys support — 1.34 is EOL
  regardless of the patch.
- **Istio 1.31.4 security release — ISTIO-SECURITY-2026-009**
  ([announcement](https://istio.io/latest/news/releases/1.31.x/announcing-1.31.4/),
  [advisory](https://istio.io/latest/news/security/istio-security-2026-009/)):
  seven CVEs plus one non-CVE fix. The most severe (CVSS 8.2) is an
  **ambient-mode mTLS bypass**: an operator-precedence bug let a
  port-level STRICT `PeerAuthentication` be skipped when the workload
  mode was PERMISSIVE under a mesh-wide STRICT policy, so plaintext
  reached a port that required mTLS. Also fixed: AuthorizationPolicy
  header-matching bypass over case sensitivity (CVSS 7.4), a stale
  conntrack entry bypassing sidecar interception (CVSS 7.4), and a
  malformed `istio.io/debug` xDS request crash-looping istiod (CVSS
  7.7). Upgrade: 1.31 → **1.31.4**, 1.30 → **1.30.8**. That is four
  security batches in seven weeks — if you have not already moved mesh
  patching to a monthly (or faster) cadence, this settles the question.
- **Cilium 1.21 remains pre-release** — `v1.21.0-pre.4` (2 November
  2026, [releases](https://github.com/cilium/cilium/releases)); the
  project now targets a v1.21.0 final release in **early February 2027**
  ([milestones](https://github.com/cilium/cilium/discussions/48369)).
  Stable line stays 1.20.x.
- **KubeCon + CloudNativeCon NA opens today** (9–12 November, Salt Lake
  City; ArgoCon co-located). Expect the next wave of announcements —
  this changelog will absorb them as they land.

## 2026-10-26 — eMudhra CA compromise hits the Go trust store (CVE-2026-111943); Cilium & Istio ship out-of-band patches

- **CVE-2026-111943: compromised eMudhra intermediate CA keys.** Go
  **1.27.3 / 1.26.10** (19 October 2026) hard-block the SPKI hashes of
  **eight compromised eMudhra intermediate CA keys** in `crypto/x509`, so
  no certificate chain under them verifies anymore
  ([Go issue #82345](https://github.com/golang/go/issues/82345),
  [Talos](https://blog.talosintelligence.com/compromised-intermediate-certificates/),
  [Threat Landscape analysis](https://threatlandscape.io/blog/go-hard-blocks-emudhra-intermediate-ca-keys-cve-2026-111943)).
  - The Go advisory does not name the CA; independent analysis ties the
    eight keys to intermediates under the **emSign Root TLS CA - G3** and
    **emSign Root CS CA - G3** hierarchies. The companion
    **CVE-2026-111944** covers the non-Go trust stacks
    ([Qualys](https://blog.qualys.com/product-tech/2026/10/23/how-to-identify-compromised-emudhra-certificates-with-qualys-cve-2026-111943-and-cve-2026-111944/)).
  - The operational trap: **upgrading the Go toolchain patches nothing by
    itself.** Every Go-built image in the cluster — controllers,
    webhooks, CNI, operators — must be *rebuilt* with Go ≥ 1.27.3 /
    1.26.10 (or patched by its vendor) before it stops trusting the
    compromised intermediates. Treat this as a fleet-wide image-rebuild
    event, not a package update. See [security.md](security.md).
- **Cilium v1.20.4 / v1.19.10 / v1.18.16** (23 October) — out-of-band
  security patch: Go 1.26.10, deps refreshed
  ([release](https://github.com/cilium/cilium/releases/tag/v1.20.4)).
  Also fixes a **v1.20.3 regression** where Gateway API `BackendTLSPolicy`
  handling caused high CPU and traffic-forwarding failure, plus the usual
  bugfix batch. See [networking.md](networking.md).
- **Istio 1.31.3 / 1.30.7** (21 October,
  [announcement](https://istio.io/latest/news/releases/1.31.x/announcing-1.31.3/),
  [ISTIO-SECURITY-2026-008](https://istio.io/latest/news/security/istio-security-2026-008/)):
  Go 1.26.10 in istiod/istioctl/pilot-agent and rustls-webpki 0.103.16 in
  ztunnel reject the compromised chains, and **emSign ECC Root CA - G3**
  is dropped from the ubuntu-based and distroless image CA bundles. Also:
  the ambient node-untaint controller can now wait for **ztunnel
  readiness** (`PILOT_NODE_UNTAINT_CHECK_ZTUNNEL=true`, off by default),
  and istiod auto-renews an expired self-signed CA in `istio-ca-secret`
  instead of failing to start. That is **three Istio security batches in
  five weeks** — budget for monthly mesh patching, ambient included.
  **Istio 1.32.0-beta.0** (22 October) opened the next dev cycle.
- **Kubernetes 1.34 reaches end of life on 27 October 2026** — this week
  (flagged last run). v1.34.12 (15 September) was its final patch;
  clusters still on 1.34 stop receiving CVE fixes immediately
  ([patch-releases page](https://kubernetes.io/releases/patch-releases/)).
- **The Kubernetes October patch round still has not landed.** As of
  26 October, `dl.k8s.io/release/stable-1.37.txt` still resolves to
  **v1.37.1** (next: 1.37.2) and stable-1.36 to v1.36.5 (next: 1.36.6) —
  the mid-October round is now ~two weeks late. The 1.38 cycle is
  unchanged at alpha.2; Code/Test Freeze lands 16–17 November and GA on
  16 December ([schedule](https://www.kubernetes.dev/resources/release/)).
- **Argo CD v3.6.0-rc4** (22 October) — bug fixes (sharding recompute
  when an unknown cluster appears, SSH fetch through SOCKS5 proxies,
  server-side diff false positives), Go 1.27.3; GA target remains
  3 November
  ([release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.0-rc4)).
  Bugfix patches **v3.5.6** (20 October) and **v3.3.18** (22 October) are
  current on the older lines.
- **Gateway API v1.7.0-rc.3** (23 October,
  [release](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0-rc.3)):
  **rc.2 was retired** after a problem with its release manifests;
  pre-routing listener filters can now attach via **ListenerSet**
  (GEP-5224); `HTTPRouteRetry.Attempts` reverted to `*int` with minimum 0
  so retries can be disabled per rule; **TLSRouteMixedMode** moved to the
  Standard channel.
- **Karpenter v1.15.1 + v1.14.3** (23 October) — patch releases on both
  current lines
  ([release](https://github.com/kubernetes-sigs/karpenter/releases/tag/v1.15.1)).
- **Kueue v0.20.3 / v0.19.10** (22 October,
  [release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.20.3)):
  MultiKueue **RayService in-tree autoscaling** on worker clusters
  (feature gate), a classical-preemption candidate-order cache (alpha),
  and a DRA quota-charging fix for DeviceClasses requested by implicit
  extended-resource name.
- **vCluster v0.37.4** (20 October) — patch on the stable line; the
  v0.38 alpha series is in flight
  ([release](https://github.com/loft-sh/vcluster/releases/tag/v0.37.4)).
- **Unchanged:** Velero v1.18.4, Tetragon v1.7.1, Cluster API v1.14.3,
  KubeVirt v1.10.0-beta.0. No CNCF graduations and no notable production
  post-mortems surfaced this week. KubeCon + CloudNativeCon NA opens
  9–12 November in Salt Lake City — expect the next announcement wave
  there.

## 2026-10-19 — Istio 1.31.2 security batch (ISTIO-SECURITY-2026-007); two backfilled Kubernetes CVEs; 1.34 EOL on 27 October

- **Istio 1.31.2 / 1.30.6 / 1.29.9** shipped on 15–16 October 2026 as
  security release **ISTIO-SECURITY-2026-007**
  ([1.31.2 announcement](https://istio.io/latest/news/releases/1.31.x/announcing-1.31.2/),
  [advisory](https://istio.io/latest/news/security/istio-security-2026-007/)):
  - Two Envoy CVEs: **GHSA-8vc2-jrm4-835w** (CVSS 7.5) and
    **GHSA-47vj-9r25-wv5j** (CVSS 6.5) — unauthenticated crashes of the
    OAuth2 and api_key_auth HTTP filters on CONNECT requests without a
    `:path` header.
  - Two Istio CVEs: **GHSA-w44g-8m76-8gc5** (CVSS 7.4) —
    AuthorizationPolicy method rules bypassed over HTTP/2 by changing
    the case of the method — and **GHSA-7p2q-4xvg-vxc6** (CVSS 7.7) —
    istiod crashes in **ambient mode** when a ServiceEntry claims the
    address of an IP-addressed waypoint.
  - Hardening: `istioctl` now verifies the istiod certificate when
    talking to XDS (`--insecure` to skip); `istioctl manifest translate`
    escapes values to close a shell-injection hole; the Wasm OCI
    fetcher's plaintext-HTTP retry is now allowlist-only
    (`WASM_INSECURE_REGISTRIES`); a new `MAX_RA_WORKLOAD_CERT_TTL`
    (default 48h) caps certificate TTL on the experimental Kubernetes
    CSR RA path.
  - This is the second security batch in four weeks (006 landed
    21 September): treat Istio as a monthly-patch dependency — ambient
    included. See [networking.md](networking.md).
- **Backfill — Kubernetes disclosed two Medium CVEs**, both fixed in the
  23 September patch round (v1.37.1 / 1.36.5 / 1.35.9 / 1.34.12) that
  this changelog covered on 28 September without the CVE details:
  - **CVE-2026-2270** (CVSS 5.9, disclosed 23 September): a confused
    deputy in the StatefulSet controller lets a user with
    namespace-scoped write on StatefulSet *and* ControllerRevision
    objects create a **cross-namespace Pod** with full control over its
    spec and metadata. Fixed by restoring only `spec` from
    ControllerRevisions. Directly relevant to multi-tenant clusters
    ([advisory](https://discuss.kubernetes.io/t/security-advisory-cve-2026-2270-statefulset-and-controllerrevision-write-permissions-allow-cross-namespace-pod-creation/35276),
    [issue #142097](https://github.com/kubernetes/kubernetes/issues/142097)).
  - **CVE-2026-19444** (CVSS 6.5, disclosed 28 September): `kubectl cp`
    path traversal on **Windows clients** — a malicious tar binary in a
    container can write files to arbitrary paths on the local machine,
    limited by the local user's permissions. Linux/macOS clients are
    unaffected; remediation is a client upgrade to kubectl ≥ v1.34.12 /
    1.35.9 / 1.36.5
    ([advisory](https://discuss.kubernetes.io/t/security-advisory-cve-2026-19444-kubectl-cp-path-traversal-on-windows-allows-arbitrary-file-writes/35301),
    [issue #141294](https://github.com/kubernetes/kubernetes/issues/141294)).
    See [security.md](security.md).
- **Kubernetes 1.34 reaches end of life on 27 October 2026**
  ([patch-releases page](https://kubernetes.io/releases/patch-releases/)).
  1.34 entered maintenance mode on 27 August; v1.34.12 (15 September)
  was its final patch. Clusters still on 1.34 stop receiving CVE fixes
  next week — finish the move to 1.35/1.36/1.37 now.
- **The October patch round has not landed yet.** As of 19 October,
  `dl.k8s.io/release/stable-1.37.txt` still resolves to **v1.37.1** and
  `latest.txt` to v1.38.0-alpha.2; the expected 1.37.2 / 1.36.6 /
  1.35.10 round slips past the mid-October estimate
  ([stable-1.37.txt](https://dl.k8s.io/release/stable-1.37.txt)).
- **Argo CD v3.6.0-rc3** published 15 October
  ([release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.0-rc3)):
  mostly bug fixes (reposerver CMP goroutine/stale-manifest leak, OCI
  tag-list caching, escaped repo-creds URL routing) plus configurable
  **Dex TLS cipher suites and curve preferences**. GA target remains
  3 November 2026; keep 3.5.5 in production until then.
- **Cilium v1.20.3** (+ v1.19.9, v1.18.15) shipped 15 October
  ([release](https://github.com/cilium/cilium/releases/tag/v1.20.3)):
  regular patch, no CVEs. Notable fixes: a conntrack GC race that could
  delete a live connection's NAT mapping and reallocate its SNAT source
  port, and the operator now **errors on CiliumNetworkPolicies with
  `nodeSelector`** instead of silently enforcing nothing. Cilium 1.21
  remains pre-release (v1.21.0-pre.3).
- **Kueue v0.20.2 and v0.19.9** published 15 October
  ([release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.20.2)):
  bug fixes including a DRA admission charge recompute when a Workload
  is updated mid-scheduling, FairSharing preemption fixes, and kueuectl
  CLI corrections.
- **Karpenter v1.14.2** published 16 October — a patch on the v1.14 LTS
  line
  ([release](https://github.com/kubernetes-sigs/karpenter/releases/tag/v1.14.2));
  v1.15.0 remains the current line.
- **KubeVirt v1.10.0-beta.0** published 13 October
  ([release](https://github.com/kubevirt/kubevirt/releases/tag/v1.10.0-beta.0)):
  beta with breaking changes — the launcher-plugin `spec.domainHooks` is
  renamed `spec.launcherHooks` (explicit hook points; `PreVMStop` →
  `OnVMStop`), virt-launcher-monitor no longer handles Istio sidecar
  termination (**Istio ≥ 1.27 required**, or native sidecar mode), and
  virt-export Services move to headless on 8443. Do not run in
  production.
- **Cluster API v1.14.3** (7 October, backfill)
  ([release](https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.14.3)):
  bug-fix patch (KCP etcd-member matching, owner-reference resolution);
  support matrix unchanged — management clusters v1.33–v1.37, workload
  clusters v1.31–v1.37. grpc bumped to 1.83.2 for security advisories.
- **Unchanged since last run:** Gateway API v1.7.0-rc.1 (8 October) is
  still the newest tag — no v1.7 GA yet; Velero v1.18.4 and Tetragon
  v1.7.1 remain current; no new CNCF graduations; no notable production
  post-mortems surfaced this week. KubeCon + CloudNativeCon NA is
  9–12 November in Salt Lake City — expect the next major announcement
  wave there.

## 2026-10-12 — Argo CD security advisory batch (4 CRITICAL); Karpenter v1.15 GA; Gateway API v1.7 RC1

- **Argo CD disclosed eight security advisories on 6 October 2026**, four
  CRITICAL, fixed in **v3.6.0-rc2, v3.5.4, v3.4.10, and v3.3.15**
  ([3.6.0-rc2 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.0-rc2)):
  - CRITICAL: a Kustomize **remote ref** can run commands in the repo-server
    ([GHSA-9v9p-x54c-58gc](https://github.com/argoproj/argo-cd/security/advisories/GHSA-9v9p-x54c-58gc));
    a Kustomize **Helm config home** can run commands in the repo-server
    ([GHSA-fw5c-w8rc-j7fx](https://github.com/argoproj/argo-cd/security/advisories/GHSA-fw5c-w8rc-j7fx));
    a **Jsonnet import can read files** from the repo-server
    ([GHSA-m3vr-7329-44ww](https://github.com/argoproj/argo-cd/security/advisories/GHSA-m3vr-7329-44ww));
    **AppProject restrictions are bypassed** by PreDelete/PostDelete resource
    hooks ([GHSA-fmxq-cgp8-87wp](https://github.com/argoproj/argo-cd/security/advisories/GHSA-fmxq-cgp8-87wp),
    **CVE-2026-77459**).
  - HIGH: login failure rate limit bypassable via concurrent requests
    ([GHSA-4439-h7jw-5cjj](https://github.com/argoproj/argo-cd/security/advisories/GHSA-4439-h7jw-5cjj),
    CVE-2025-61560); command injection via a repository proxy URL on SSH Git
    remotes ([GHSA-j6cw-g6p4-7hch](https://github.com/argoproj/argo-cd/security/advisories/GHSA-j6cw-g6p4-7hch),
    CVE-2026-55797). Two MODERATE: extension-proxy RBAC ignores the
    application namespace with `applications-in-any-namespace` enabled, and
    an oversized OCI manifest can exhaust repo-server memory.
  - Two **potentially-breaking hardening changes** ship with the fixes:
    Kustomize builds that render Helm charts no longer honor
    `helmGlobals.configHome` (Helm plugins registered there stop loading),
    and OCI manifests larger than **4 MiB are rejected**.
  - Production guidance: upgrade to **3.5.4 / 3.4.10 / 3.3.15 or newer**
    immediately; bugfix patches v3.5.5 / v3.4.11 / v3.3.16 followed on
    12 October 2026. See [gitops-and-delivery.md](gitops-and-delivery.md)
    and
    [ADR 0013](../scenarios/fintech-payments/decisions/0013-argocd-security-hardening.md).
- **Karpenter v1.15.0 GA'd on 10 October 2026**, one quarter after the v1.14
  LTS line ([release](https://github.com/kubernetes-sigs/karpenter/releases/tag/v1.15.0);
  [AWS provider v1.15.0](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.0)
  the same day). Headlines: **DRA prioritized alternatives** support; a new
  **VPA prediction controller and store** (Karpenter's first step toward
  predictive node scaling); default **pod topology spread awareness** when
  bin-packing; accounting for **instance-type volume limits** at
  provisioning time; node repair reclassified as **voluntary disruption**
  with terminate-first drift for capacity-constrained NodePools; **reboot**
  as a node action; a feature-gated pod deletion-cost controller; and new
  disruption metrics (`karpenter_pods_disrupted_total`, `consolidation_policy`
  and `termination_mode` labels). The upgrade guide graduates the **Capacity
  Buffers API to v1beta1** (new `autoscaling.x-k8s.io` CRD — upgrade the
  standalone `karpenter-crd` chart alongside the controller). See
  [control-plane-and-node-lifecycle.md](control-plane-and-node-lifecycle.md).
- **Gateway API v1.7.0-rc.1 shipped on 8 October 2026**
  ([release](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0-rc.1),
  alongside the v1.6.3 patch). **HTTPRoute Retries (GEP-1731)** — `codes`,
  `attempts`, `backoff` — graduates to the **Standard channel**. New in
  Experimental: per-address **Gateway Address Routability** (GEP-5093), a
  **standardized attribute dictionary** based on OpenTelemetry semantics
  (GEP-5253), session persistence moved to **XBackend** (GEP-1619/4894),
  **pre-routing listener filters** (GEP-5224), **ClusterTrustBundle** support
  in `caCertificateRefs` (GEP-5075), and the `XTelemetryPolicy`
  distributed-tracing API (GEP-4768). See [networking.md](networking.md).
- **Kubernetes v1.38.0-alpha.2** was published on 7 October 2026
  ([release](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-alpha.2));
  `latest.txt` now resolves to it while `stable-1.37.txt` remains v1.37.1
  (no new patch this week). The 1.38 cycle's headline security work is the
  start of the **post-quantum migration**: ML-DSA (FIPS 204) support across
  the control plane — **Beta** pod-certificate signing via
  `PodCertificateRequest` and projected volumes, PKCS#10 CSR signing behind
  the `CertificateSigningRequestMLDSA` feature gate, kubelet client/server
  key-algorithm selection (ECDSA/RSA/ML-DSA), client-go ML-DSA keys via Go
  1.27 `crypto/mldsa`, and kubeadm `ML-DSA-44/65/87` encryption algorithms
  ([1.38 changelog](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)).
  See [security.md](security.md).
- **Kueue v0.20.1 and v0.19.8** patches shipped on 8 October 2026
  ([release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.20.1)),
  the first patches after the breaking v0.20.0.
- **KubeVirt v1.9.1** was tagged on 12 October 2026 — 83 changes including
  libvirt 11.10.0, Windows crash-dump handling, and Vera Rubin GPU
  passthrough recognition
  ([release](https://github.com/kubevirt/kubevirt/releases/tag/v1.9.1)).
  GitHub flags it pre-release at time of writing — verify before upgrading.
- **Backfill — Istio 1.31.1** (21 September 2026) is a security release
  fixing **ISTIO-SECURITY-2026-006**: 13 CVEs — Envoy heap use-after-free on
  HTTP/2 trailers, a `safe_regex` negative-match **fail-open** in RBAC, a
  QUIC HTTP/3 use-after-free, plus Istio fixes for an EnvoyFilter
  control-plane DoS and a **BackendTLSPolicy fail-open on sidecars** (CVSS
  7.7) ([advisory](https://istio.io/latest/news/security/istio-security-2026-006/)).
  Patches: 1.31.1, 1.30.5, 1.29.8. The 1.32 dev cycle opened with
  `1.32.0-alpha.0` on 5 October 2026. See [networking.md](networking.md).

## 2026-10-05 — Kueue v0.20 GA; Kubernetes 1.38 cycle opens; Argo CD 4.0 visioning starts

- **Kueue v0.20.0** was released on 30 September 2026
  ([GitHub release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.20.0);
  v0.19.7 and v0.18.11 shipped the same day). This is a breaking release: the
  `kueue.x-k8s.io/v1beta1` API is **removed** — v1beta2 is the only served
  version, and upstream provides a
  [migration script](https://raw.githubusercontent.com/kubernetes-sigs/kueue/main/hack/migrate-to-v1beta2.sh).
  Headline changes:
  - **DRA feasibility checking** — the `KueueDRADeviceFeasibility` gate
    (Alpha, off by default) makes Kueue check per-node device availability
    before admitting a Workload that uses ResourceClaimTemplates, so quota is
    no longer reserved for Workloads the kube-scheduler cannot place.
  - **AdmissionFairSharingAnchorAtQuotaReservation** and
    **WorkloadPriorityClassDefaulting** both graduate to Beta (on by default);
    the latter auto-assigns the default WorkloadPriorityClass to workloads
    that do not specify one.
  - KubeRay v1.7 History Server options in MultiKueue; collector-sidecar
    resource accounting in Ray quotas; a LeaderWorkerSet quota-bypass fix
    behind the new `LWSImmutableGroupSize` gate (Beta); KueueViz RBAC checks
    via SubjectAccessReview.
  - See [ai-ml-workloads.md](ai-ml-workloads.md).
- **Kubernetes v1.38.0-alpha.1** was tagged on 23 September 2026 (GitHub
  release published 29 September), opening the 1.38 cycle
  ([sig-release schedule](https://git.k8s.io/sig-release/releases/release-1.38/README.md)):
  Enhancements Freeze passed on 30 September, Code/Test Freeze lands 16–17
  November, and **GA is 16 December 2026**. `dl.k8s.io/release/stable-1.37.txt`
  still resolves to v1.37.1; 1.37 remains the stable line until then.
- **Argo CD 4.0 visioning has begun.** The CNCF's ArgoCon NA preview
  (30 September 2026,
  [CNCF blog](https://www.cncf.io/blog/2026/09/30/argocon-north-america-2026-what-to-expect-as-the-argo-community-looks-toward-cd-4-0/))
  reports accelerating work across the Argo projects and the start of the
  community visioning process for Argo CD 4.0. ArgoCon NA is co-located with
  **KubeCon + CloudNativeCon NA (9–12 November 2026, Salt Lake City)**; Argo
  CD 3.6 GA remains targeted for 3 November 2026. See
  [gitops-and-delivery.md](gitops-and-delivery.md).
- **Cilium v1.21.0-pre.3** shipped 2 October 2026
  ([release](https://github.com/cilium/cilium/releases/tag/v1.21.0-pre.3)),
  adding the `lbipam.cilium.io/sharing-permit-different-pods` LB IPAM
  annotation so Services with `externalTrafficPolicy=Local` can share an IP
  when they select different Pods. Still pre-release; the stable line remains
  1.20 (v1.20.2, 16 September 2026). Do not upgrade production.
- **Karpenter v1.15** (the next quarterly minor after the v1.14 LTS) is in
  development — the AWS provider repo already documents the `spec.kubelet`
  validation changes shipping in v1.15.0
  ([PR #9656](https://github.com/aws/karpenter-provider-aws/pull/9656)).
- **Cluster API v1.14.2** (8 September 2026) is current (backfill; the docs
  previously pinned v1.14.1). The patch adds a `--tls-curve-preferences`
  manager flag plus KCP/ClusterClass fixes
  ([release](https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.14.2)).

## 2026-09-28 — Kubernetes 1.37.1 ships; Velero's CNCF move (backfill); Kueue v0.20 RC

- **Kubernetes v1.37.1** was released on 23 September 2026
  ([GitHub release](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.1),
  [patch-releases page](https://kubernetes.io/releases/patch-releases/)),
  alongside **v1.36.5, v1.35.9, and v1.34.12** for the older supported
  branches. `dl.k8s.io/release/stable-1.37.txt` now resolves to v1.37.1.
  Notable fix: a **v1.34+ regression** handling containers whose environment
  values come from Secret objects containing binary non-UTF-8 data
  ([changelog](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md)).
  The first patch is the gate several managed offerings wait for before
  enabling a new minor (EKS historically ships a minor only after its first
  patch), so expect 1.37 rollout on managed services to accelerate.
- **Velero joined the CNCF as a Sandbox project** (backfill): the CNCF TOC
  accepted the application and the move was announced at KubeCon +
  CloudNativeCon Europe 2026 in Amsterdam
  ([Velero blog](https://velero.io/blog/velero-joins-cncf-sandbox/),
  [CNCF news](https://www.cncf.io/news/2026/04/02/the-new-stack-why-broadcom-gave-velero-to-the-cncf-sandbox-and-what-it-means-for-kubernetes-data-protection/)).
  Broadcom (which inherited Velero via the VMware acquisition of Heptio)
  donated the project; the repository moved from `vmware-tanzu/velero` to the
  neutral [`velero-io` GitHub organization](https://github.com/velero-io/velero),
  and maintainers now include Broadcom, Red Hat, and Microsoft. Velero reports
  10,000+ GitHub stars and 500M+ Docker Hub pulls. Single-vendor governance
  risk is now off the table for the de-facto default Kubernetes backup tool —
  see [multi-cluster-and-resilience.md](multi-cluster-and-resilience.md).
  Current line: **v1.18.4** (2026-09-28; v1.18.3 on 2026-09-21).
- **Kueue v0.20.0-rc.1** was published on 24 September 2026
  ([GitHub release](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.20.0-rc.1)).
  GA of the v0.20 line is imminent; v0.19.x remains the stable line until then.

## 2026-09-21 — Argo CD 3.6 RC1 ships; Kubernetes 1.37.1 slips; containerd 1.7 leaves support

- **Argo CD v3.6.0-rc1** was released on 16 September 2026
  ([GitHub release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.0-rc1),
  [release blog](https://blog.argoproj.io/argo-cd-v3-6-rc1-is-here-c0b562dc78d1)).
  GA remains targeted for 3 November 2026. Headline improvements: lower
  controller memory usage, a faster web UI, and better rollout visibility. The
  changelog also adds ApplicationSet **progressive-sync metrics** and condition
  reasons, built-in **health checks for Kyverno and TLSRoute**, **CloudNativePG
  hibernate/rehydrate actions**, and configurable Dex TLS minimum versions. RCs
  are test-only: keep 3.5 in production until 3.6.0 GA.
- **Kubernetes 1.37.1 has slipped** past its 2026-09-15 target date
  ([1.37 patch schedule](https://kubernetes.io/releases/1.37/)). As of
  21 September 2026, `dl.k8s.io/release/stable-1.37.txt` still resolves to
  **v1.37.0** and the
  [patch-releases page](https://kubernetes.io/releases/patch-releases/) lists
  1.37.1 as the next release. Providers that hold new minors until the first
  patch (EKS has historically followed this pattern — see the
  [1.37 breaking-changes roundup](https://shattered.io/kubernetes-1-37-release-breaking-changes-2026/))
  will keep 1.37 out of production channels until it lands.
- **containerd 1.7 reaches the end of extended support in September 2026**
  ([containerd releases page](https://containerd.io/releases/)). Committer
  support ended on 10 March 2026; the extended window through September 2026
  (maintained by two committers, focused on GKE with Kubernetes 1.30–1.32) is
  now closing. Kubernetes does not force a runtime upgrade at that date — the
  maintainers simply stop shipping patches
  ([analysis](https://dev.to/ntctech/the-kubernetes-137-deadline-that-doesnt-exist-and-the-one-that-does-1417)) —
  but plan the move to a containerd 2.x LTS line before your next node-image
  refresh.

## 2026-09-14 — Karmada graduates CNCF; multi-cluster scheduling for AI goes production-grade

- **Karmada graduated from the CNCF** on 8 September 2026, announced at the
  KubeCon + CloudNativeCon + OpenInfra Summit + PyTorch Conference China 2026
  in Shanghai
  ([CNCF announcement](https://www.cncf.io/announcements/2026/09/07/cloud-native-computing-foundation-announces-karmada-graduation/)).
  Karmada extends the standard Kubernetes API with centralized placement,
  propagation, failover, and multi-cluster autoscaling; it joined as a Sandbox
  project in September 2021, moved to Incubating in December 2023, and has grown
  to 1,214+ contributors across 292 organizations. Named adopters include
  Bloomberg, Wellhub, Alibaba Cloud, Huawei, and Trip.com.
- **Karmada v1.19** advances multi-component scheduling for distributed AI
  training jobs and promotes **priority-based scheduling to Beta (enabled by
  default)** so critical workloads are placed first across the fleet. The 2026
  roadmap points at multi-cluster queuing for AI/batch and multi-cluster
  **Dynamic Resource Allocation (DRA)** across GPUs and other accelerators.
- **Why it matters:** multi-cluster workload placement is no longer a
  DIY-layer decision. Karmada now has the security audit, governance, and
  adoption signal to be a safe default for fleet scheduling — especially for
  teams stretching GPU capacity across clusters. See
  [multi-cluster-and-resilience.md](multi-cluster-and-resilience.md).

## 2026-09-14 — Upcoming releases to watch

- **Argo CD v3.6** targets RC1 on 15 September 2026 and GA on 3 November 2026
  ([release tracking issue](https://github.com/argoproj/argo-cd/issues/29396)).
  Minor-release cadence is quarterly; 3.5 remains the supported stable line until
  then.
- **Cilium 1.21** is in pre-release (`v1.21.0-pre.2`); the changelog already
  shows AWS managed prefix-list support in Cilium policies. No stable release
  yet — do not upgrade production to a pre-release.

## 2026-08-17 — Kubeflow graduates from the CNCF (backfilled 2026-09-21)

- **Kubeflow graduated from the CNCF** on 17 August 2026
  ([CNCF announcement](https://www.cncf.io/announcements/2026/08/17/cncf-announces-kubeflows-graduation-solidifying-the-standard-for-cloud-native-ai-operations/),
  [Kubeflow blog](https://blog.kubeflow.org/graduation/)). The Kubernetes-native
  ML platform reports 6,600+ contributors across 1,000+ organizations, 33,000+
  GitHub stars, ~260M PyPI downloads of its Python packages, and named adopters
  including Bloomberg, NVIDIA, Red Hat, LinkedIn, and Spotify. Graduation
  required a third-party security audit and a formalized steering committee.
  With DRA stable (1.34+) and gang scheduling beta (1.37) in core, the 2026
  "Kubernetes-native AI platform" stack now has every layer CNCF-sanctioned.
  See [ai-ml-workloads.md](ai-ml-workloads.md).
- **k8gb** — DNS-based global service load balancing for Kubernetes — **became
  a CNCF incubating project** on 5 August 2026
  ([announcement](https://www.cncf.io/announcements/2026/08/05/k8gb-becomes-a-cncf-incubating-project/)).
  Relevant to cross-region failover designs that prefer DNS over Cluster Mesh;
  see [multi-cluster-and-resilience.md](multi-cluster-and-resilience.md).
