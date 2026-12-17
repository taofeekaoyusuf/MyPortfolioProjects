# MyPortfolioProjects

Portfolio entry repository. Each project is an independent GitHub repository linked here as a Git submodule.

## Projects

- [cicd-devsecops-kubernetes-pipeline](https://github.com/taofeekaoyusuf/cicd-devsecops-kubernetes-pipeline)
- [cloud-native-observability-platform](https://github.com/taofeekaoyusuf/cloud-native-observability-platform)
- [disaster-recovery-and-kubernetes-chaos-engineering](https://github.com/taofeekaoyusuf/disaster-recovery-and-kubernetes-chaos-engineering)
- [gitops-based-kubernetes-deployment-with-argocd](https://github.com/taofeekaoyusuf/gitops-based-kubernetes-deployment-with-argocd)
- [high-availability-kubernetes-architectural-platform](https://github.com/taofeekaoyusuf/high-availability-kubernetes-architectural-platform)
- [medical-iot-edge-to-cloud-platform](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform)
- [medical-iot-load-testing](https://github.com/taofeekaoyusuf/medical-iot-load-testing)
- [production-grade-kuberetes-platform-with-terraform](https://github.com/taofeekaoyusuf/production-grade-kuberetes-platform-with-terraform)
- [resilient-messaging-and-iot-event-processing](https://github.com/taofeekaoyusuf/resilient-messaging-and-iot-event-processing)
- [secure-iot-device identitiy-and-certificate-management](https://github.com/taofeekaoyusuf/secure-iot-device-identitiy-and-certificate-management)

## Clone locally

```sh
git clone --recurse-submodules https://github.com/taofeekaoyusuf/MyPortfolioProjects.git
```

Repositories are public and can be cloned without GitHub authentication. The initial setup branch is `chore/bootstrap`; future default-branch changes are separate work.

Each submodule records a specific child commit. Commit and push changes inside the child repository first, then commit and push its updated reference in this parent. An ordinary recursive clone checks submodules out at their recorded commits; create a work branch before editing them.

The medical IoT platform targets local implementation first. Stage 2 documents local and future cloud architecture. Stage 3 adds a locked Python foundation, event validators, service scaffolds and measured local MQTT feasibility up to 1,000 clients. Stage 4 adds a persistent local registry, certificate-based MQTT identity, access controls and tested rotation/revocation. Stage 5 adds deterministic 25,000/50,000-identity offline manifests and a bounded local TLS simulator with durable spooling, replay and crash recovery; the measured live demonstration used ten devices. Stage 6 adds validated MQTT ingress, bounded Redis Streams admission and tested acknowledgement/outage recovery. Stage 7 adds PostgreSQL telemetry persistence, transactional deduplication, recoverable Redis consumers and application commit receipts; 188 regression tests passed. Stage 8 adds ordered health snapshots, heartbeat expiry, battery hysteresis and durable incidents with acknowledgement/recovery audit; 208 regression tests passed. Stage 9 adds FastAPI queries, local OIDC authentication, viewer/operator/administrator roles and audited, idempotent administration; 234 regression tests passed. Stage 10 adds local Prometheus metrics, Grafana dashboards and sampled structured logging. All 236 tests passed. Stage 11 packages a one-pump Docker Compose demonstration with 16 healthy services and verified restart recovery. Stage 12 deploys workers with kind and Helm and verifies one, two and four processors, automatic scaling and pod replacement. Stage 13 verifies 270 original events across 50 authenticated pumps and tests 50,000 offline identities. Stage 14 verified 25,000 and 50,000 simultaneous authenticated MQTT sessions across ten local brokers. Full pipeline delivery was measured separately with 50 pumps. [Results and limits](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/blob/feat/stage-14-local-scale/docs/evidence/stage14.md) are on `feat/stage-14-local-scale`. Stage 15 and cloud deployment require separate approval.
