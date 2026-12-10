# 10 Full Stack Infra — BLOCKED

Revision `02a837c`, verified 2026-12-09. Nothing has been deployed (`docs/build/implementation-status.md`). Detail: `docs/build/deploy/gke-verification-packet.md`.

## Exists
One Helm chart, `brandme-infra/helm/brandme`: 4 Deployments, a migrations Job, an outbox-retention CronJob, Ingress with ManagedCertificate, 6 NetworkPolicies, a PDB, 3 ServiceAccounts with Workload Identity, resource requests and limits (`values.yaml:122-124`), secrets by `secretKeyRef` to pre-created Secrets. Validated by `scripts/validate-helm.sh` in `deploy-validate.yml`. Credential manifest and rotation runbook exist (`docs/build/security/`, `docs/build/runbooks/credential-rotation.md`).

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| HIGH | Chart omits brain, policy, the consumer frontend, `rights_commands`, `persona.jobs`, `persona.ingress`; `consumerDomains.enabled: false` by default | `values.yaml:190-191` |
| HIGH | No alert rules, dashboards, ServiceMonitor or log pipeline. `brandme_core/telemetry.py` is imported by no deployed process; the gateway has no metrics endpoint | grep, 2026-12-09 |
| BLOCKER | No DR: no backup schedule, no multi-region config, no recovery runbook | `data.md` |
| MED | Startup, readiness and liveness probes hit static 200 routes; a process with a dead database reads healthy (F-SEC-002) | `brandme-gateway/src/routes/health.ts:16`, `templates/gateway.yaml:111-121` |
| MED | No HPA; no Secret Manager sync (ExternalSecret or CSI); Secrets are created out of band | chart templates |
| MED | Image publishing targets `lux-realestate-app` with a long-lived key; project unconfirmed by the owner (F-SEC-004, D-5) | `.github/workflows/ci-cd.yml:41,366` |
| — | No Terraform or other IaC for the cluster, Spanner instance, buckets or IAM | `brandme-infra/` holds only `helm/` |

## Next 3
1. Owner confirms the project; move publishing to workload identity federation (the deploy job already uses it, `ci-cd.yml:462`).
2. Readiness probes that touch Spanner; one metrics endpoint per process; four alerts to start (5xx rate, p95 latency, outbox lag, migration ledger not clean).
3. Add the missing processes to the chart, or record each as out of scope in `product.md`'s cut.

## Verify
`scripts/validate-helm.sh` · `helm template` renders every process in the cut · a sandbox deploy recorded in the verification packet with probe failure demonstrated by stopping the emulator.
