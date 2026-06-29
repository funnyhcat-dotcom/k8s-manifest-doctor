# k8s-manifest-doctor

A zero-dependency CLI that audits Kubernetes manifests for production readiness: resource limits, probes, non-root security contexts, unsafe images, privileged containers, and service exposure risks.

```bash
npx k8s-manifest-doctor k8s/deployment.yaml --profile strict
npx k8s-manifest-doctor k8s/all.yaml --format markdown
```

## Why people use it

Kubernetes YAML is easy to copy, hard to review, and painful to debug in production. Missing resource limits, `latest` images, privileged containers, hardcoded secrets, no probes, and public `LoadBalancer` services can turn a simple deploy into an outage or security incident. This tool gives maintainers a fast local/CI checklist before manifests ship.

## Checks

- Resources are present and have `kind` / `metadata.name`.
- Workloads avoid `latest` image tags.
- Strict mode recommends image digest pinning.
- Containers define `resources.requests` and `resources.limits`.
- Containers include `readinessProbe` and `livenessProbe`.
- Containers include `securityContext`.
- Containers set `runAsNonRoot: true`.
- Privileged containers are rejected.
- `allowPrivilegeEscalation: true` is rejected.
- Strict mode recommends `readOnlyRootFilesystem: true`.
- Strict mode recommends dropping Linux capabilities.
- Hardcoded secret-looking `env.value` entries are rejected.
- `LoadBalancer` and `NodePort` services are flagged for review.
- Ingress resources are checked for TLS and SSL redirect risks.
- Strict mode recommends explicit non-default namespaces and `NetworkPolicy`.

## CLI

```text
k8s-manifest-doctor <manifest.yaml> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx k8s-manifest-doctor k8s/deployment.yaml --profile strict --fail-on-warning
```

## Good fit for

- SaaS Kubernetes deployments
- Helm-rendered YAML snapshots
- GitOps repositories
- starter templates
- pull request checks for manifest changes
