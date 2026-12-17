# MyPortfolioProjects

Portfolio entry repository. Each project is an independent GitHub repository linked here as a Git submodule.

## Featured project · Medical IoT

[Explore the platform](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/tree/docs/stage-15-walkthrough) · [Follow the demonstration](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/blob/docs/stage-15-walkthrough/docs/walkthrough.md) · [Operate it locally](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/blob/docs/stage-15-walkthrough/docs/runbook.md)

A simulated infusion pump retries telemetry after a network interruption. Follow the event through MQTT, Redis Streams and PostgreSQL to see how the platform avoids duplicate records. The project includes FastAPI authorization, Grafana dashboards and a local Kubernetes recovery exercise.

[Capacity measurements](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/blob/docs/stage-15-walkthrough/docs/evidence/stage14.md) distinguish 50,000 simultaneous authenticated connections across ten brokers from the separate end-to-end Python test with up to 50 pumps.

[Smoke and recovery retest](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/blob/docs/stage-15-walkthrough/docs/evidence/stage15.md) covers a processor outage, Redis restart, application receipts and workstation resource limits.

## Projects

- [cicd-devsecops-kubernetes-pipeline](https://github.com/taofeekaoyusuf/cicd-devsecops-kubernetes-pipeline)
- [cloud-native-observability-platform](https://github.com/taofeekaoyusuf/cloud-native-observability-platform)
- [disaster-recovery-and-kubernetes-chaos-engineering](https://github.com/taofeekaoyusuf/disaster-recovery-and-kubernetes-chaos-engineering)
- [gitops-based-kubernetes-deployment-with-argocd](https://github.com/taofeekaoyusuf/gitops-based-kubernetes-deployment-with-argocd)
- [high-availability-kubernetes-architectural-platform](https://github.com/taofeekaoyusuf/high-availability-kubernetes-architectural-platform)
- [medical-iot-edge-to-cloud-platform](https://github.com/taofeekaoyusuf/medical-iot-edge-to-cloud-platform/tree/docs/stage-15-walkthrough)
- [medical-iot-load-testing](https://github.com/taofeekaoyusuf/medical-iot-load-testing)
- [production-grade-kuberetes-platform-with-terraform](https://github.com/taofeekaoyusuf/production-grade-kuberetes-platform-with-terraform)
- [resilient-messaging-and-iot-event-processing](https://github.com/taofeekaoyusuf/resilient-messaging-and-iot-event-processing)
- [secure-iot-device identitiy-and-certificate-management](https://github.com/taofeekaoyusuf/secure-iot-device-identitiy-and-certificate-management)

## Clone locally

```sh
git clone --branch docs/stage-15-walkthrough --recurse-submodules https://github.com/taofeekaoyusuf/MyPortfolioProjects.git
```

Repositories are public and can be cloned without GitHub authentication. The initial setup branch is `chore/bootstrap`; future default-branch changes are separate work.

Each submodule records a specific child commit. Commit and push changes inside the child repository first, then commit and push its updated reference in this parent. An ordinary recursive clone checks submodules out at their recorded commits; create a work branch before editing them.
