# 0014. Control-plane hardening after the December 2026 Kubernetes advisory pair

- Status: Accepted
- Date: 2026-12-14

## Context

On 8 December 2026 the Kubernetes Security Response Committee disclosed two
High-severity control-plane vulnerabilities, both fixed in the security patch
releases **v1.37.4 / v1.36.8 / v1.35.12** (client-go v0.37.4 / v0.36.8 /
v0.35.12) published on 9 December:

- **CVE-2026-124275 — kube-apiserver remote code execution via data race**
  ([advisory](https://github.com/kubernetes/kubernetes/issues/144789), CVSS
  8.0). A user who can create or update a CustomResourceDefinition and read
  its custom resources can execute arbitrary code as the kube-apiserver
  process, by way of an `additionalPrinterColumns[].jsonPath` using the
  JSONPath `range` keyword; the parsed template is shared across goroutines
  and races. Vulnerable since v1.11.
- **CVE-2026-126533 — crafted owner references can disclose the garbage
  collector's service account token**
  ([advisory](https://github.com/kubernetes/kubernetes/issues/144790), CVSS
  8.8). An authenticated user who can create resources and control Services,
  Pods, or Nodes can craft an `ownerReference` whose name redirects the
  garbage collector's owner lookup into the pods/services/nodes **proxy
  subresource**, causing the GC to hand its service-account token to a
  same-cluster endpoint the attacker controls. The garbage collector has
  get/list/watch/update/patch/delete on every resource, including Secrets in
  every namespace, so the token is cluster-admin equivalent. Setting an
  ownerReference requires no permission beyond creating the object.
  Vulnerable since v1.12. kubeadm clusters are affected by default
  (`--use-service-account-credentials=true`).

For the payments platform both are material: the CDE runs multi-tenant
namespaces where application teams hold resource-create rights (they must, to
deploy), and the control plane is the PCI trust boundary. A tenant able to
escalate to cluster-admin can reach card data at rest in any namespace
Secret.

## Decision

1. **Upgrade to the patched line immediately, out-of-band.** All clusters
   move to Kubernetes ≥ 1.37.4 (EKS addon/control plane and the kind/k3s
   playgrounds) under the PCI emergency-change procedure already used for
   GitOps CVEs (ADR 0013). client-go dependencies in platform controllers
   move to ≥ v0.37.4.
2. **Codify both advisory mitigations as permanent ValidatingAdmissionPolicies**
   (in addition to the patch — defense in depth):
   - `restrict-ownerreference-names`: reject ownerReference names containing
     `/` or `%` or equal to `.` / `..`. Legitimate owner references are
     always `metadata.name` values and can never look like that, so the
     policy is safe to enforce permanently (deploy with `validationActions:
     ["Audit", "Warn"]` for one cycle, then `["Deny"]`).
   - `deny-range-in-crd-printer-columns`: reject CRDs whose
     `additionalPrinterColumns[].jsonPath` uses the `range` keyword. CDE
     CRDs do not use it; new CRDs are vetted in review anyway.
3. **CRD write is an admin permission.** `create`/`update` on
   `customresourcedefinitions` moves to the platform-admin group only.
   Tenant-requested CRDs (rare) go through the platform pipeline rather than
   tenant RBAC.
4. **Constrain kube-controller-manager egress.** NetworkPolicy (Cilium)
   allows kube-controller-manager to reach the API server only. This
   neutralizes the CVE-2026-126533 redirect class even on an unpatched
   controller: the GC cannot connect to pod/node endpoints or external
   destinations.
5. **Audit logging.** Add audit rules for CRD create/update and for
   object creates that set ownerReferences, alerting on any hit from a
   non-platform identity.

## Consequences

- The VAPs are additive and should not disturb legitimate CDE workloads;
  they are deployed in `Audit`/`Warn` mode first and promoted to `Deny`
  after a soak period, per the existing policy rollout process.
- Controller-manager egress restriction requires verifying health/metrics
  endpoints (these are API-server-hosted) and any cloud-provider calls;
  tested in staging before production.
- CRD write revocation may slow a handful of developer workflows (ad-hoc
  CRD installs); the platform pipeline absorbs them.
- Residual risk: other controllers that pass user-controlled names to the
  client-go metadata client remain on the patch track (upstream guidance).

## Alternatives considered

- **Patch only, no policy hardening.** Rejected: both bugs lived in core
  for 14+ releases; the VAPs are near-zero-cost controls that also bound
  future confused-deputy variants of the same shape.
- **Mitigate only via VAPs, defer the upgrade.** Rejected: the patches fix
  the underlying races and redirect-following; policy alone leaves
  unpatched code executing under attacker influence.
- **NetworkPolicy for GC egress only.** Rejected as the sole control: the
  JSONPath race needs no network egress to exploit, and egress policy does
  not cover the apiserver RCE class.
