# deploy-charts

Central GitOps deploy repository for Pantalasa services. This repo is a **demo
fixture**: it mirrors the layout of a real, machine-generated GitOps deploy repo
(the kind a platform chart-generation service produces) so Lunar's canary
guardrail can be exercised against a realistic structure.

## Layout

```
charts/<project>/<deployment-group>/
    Chart.yaml                         # thin wrapper → shared `app` umbrella chart
    values.yaml                        # base values (enabled: false safety default)
    instances/<cluster>/
        argo-cd.yaml                   # per-cluster generator input (deleteArgoApp)
        values.yaml                    # per-cluster workload/canary config

argo-cd/applications/<project>/<deployment-group>.yaml
                                       # one ApplicationSet per deployment group;
                                       # a git-files generator fans out over
                                       # instances/*/argo-cd.yaml → one Argo
                                       # Application per cluster
```

Key points, matching how the real generator emits these files:

- **`<project>`** is the service (its git repo name) — e.g. `backend`, `auth`.
- **`<deployment-group>`** is one atomic unit (e.g. `rollout--prod`,
  `default--prod`). The environment is baked into the group name by convention,
  not a separate directory level.
- **The canary lives in the per-cluster values file**, under
  `<umbrella>.argoRollout.strategy.canary` — where `<umbrella>` is the shared
  application subchart key. It is **per-cluster**: a group can be mid-migration,
  with some clusters on Argo Rollouts and others still on plain Deployments.
- The chart itself is a thin wrapper; the workload comes from the shared `app`
  umbrella chart, configured entirely through values.

## What the demo shows

| Project | Group | Cluster | Canary? |
|---------|-------|---------|---------|
| `backend` | `rollout--prod` | `aws-use2` | ✅ Argo Rollouts canary + analysis |
| `backend` | `rollout--prod` | `aws-usw2` | ❌ **drift** — still a plain Deployment |
| `backend` | `rollout--qa` | `aws-use2` | ✅ Argo Rollouts canary + analysis |
| `auth` | `default--prod` | `aws-use2` | ❌ not adopted — plain Deployment |

Lunar's `canary-helm` collector walks this tree and reports canary status per
`(deployment-group, cluster)`; the `canary-link` collector correlates each
service back to its project so the signal shows on the service's own component.

<!-- trigger collection 1783714725 -->
