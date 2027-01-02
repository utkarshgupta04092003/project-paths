# DevOps

DevOps is the work of packaging, releasing and running software. These projects suit students who can write a small web app and want to keep it working. Afterwards you can automate releases, change settings and secrets safely, watch a running service, explain its costs and recover from failures, all on your own computer.

## Before you start

Know how to use a terminal and write a small web server in any language. Install a code editor, your language's tools, a version-control tool, a tool for sending web requests and a container tool. Some projects also use a proxy server, certificate tool, database, process supervisor (a program that restarts other programs) or local orchestrator (a system that keeps containers running). Several later projects need only ordinary local processes and files. Free local tools are enough, and no cloud account is needed. Each guide lists what you should know first.

## Projects

| Project | What you'll practice | Time |
| :--- | :--- | ---: |
| [01. Container for a Small App](01-container-for-a-small-app/) | Images, volumes and safe container settings | 4–7 hours |
| [02. One App, Three Environments](02-one-app-three-environments/) | Settings, secrets and startup checks | 5–8 hours |
| [03. Automatic Test Pipeline](03-automatic-test-pipeline/) | Automatic testing and packaging | 7–10 hours |
| [04. Reverse Proxy and HTTPS Lab](04-reverse-proxy-and-https-lab/) | Routing, certificates and forwarded headers | 8–12 hours |
| [05. Logs and Metrics Dashboard](05-logs-and-metrics-dashboard/) | Structured logs, measurements and alerts | 10–14 hours |
| [06. Backup and Restore Drill](06-backup-and-restore-drill/) | Safe backups and proven recovery | 10–15 hours |
| [07. Infrastructure from Files](07-infrastructure-from-files/) | Plans, saved state and drift (unplanned change) | 12–18 hours |
| [08. Zero-Downtime Deploy](08-zero-downtime-deploy/) | Health checks, traffic switching and rollback | 15–22 hours |
| [09. Load Test and Scaling Lab](09-load-test-and-scaling-lab/) | Capacity, load balancing and bottlenecks | 18–26 hours |
| [10. Failure Recovery Drill](10-failure-recovery-drill/) | Monitoring, fault testing and runbooks | 25–40 hours |
| [11. Multi-Service Local Stack](11-multi-service-local-stack/) | Service wiring, startup order and readiness | 8–12 hours |
| [12. Image Size Budget](12-image-size-budget/) | Image layers, multi-stage builds and size checks | 9–13 hours |
| [13. CI Matrix and Cache Lab](13-ci-matrix-and-cache-lab/) | Build combinations and cache keys | 10–14 hours |
| [14. Release Artifact Manifest](14-release-artifact-manifest/) | Repeatable builds, promotion and rollback | 10–14 hours |
| [15. Resource Cost Report](15-resource-cost-report/) | Usage rates, shared costs and budgets | 8–12 hours |
| [16. Service Error Budget](16-service-error-budget/) | Reliability targets and release holds | 8–11 hours |
| [17. Local Orchestrator Rollout Lab](17-local-orchestrator-rollout-lab/) | Health probes, memory limits and safe rollouts | 12–18 hours |
| [18. Canary Release Decision](18-canary-release-decision/) | Weighted routing and automatic rollback | 12–17 hours |
| [19. Preview Per Change](19-preview-per-change/) | Short-lived environments and cleanup | 14–20 hours |
| [20. Expand and Contract Migration](20-expand-and-contract-migration/) | Database changes across app versions | 14–19 hours |
| [21. Restore Point Shipping Drill](21-restore-point-shipping-drill/) | Snapshots, change archives and data loss limits | 12–17 hours |
| [22. Service Log Rotation](22-service-log-rotation/) | Rotation, retention, no lost lines | 7–11 hours |
| [23. Deployment Rule Checker](23-deployment-rule-checker/) | Policy checks before a deploy | 9–13 hours |
| [24. Release Order Planner](24-release-order-planner/) | Version compatibility between services | 10–14 hours |
| [25. Live Config Reload](25-live-config-reload/) | Changing settings without a restart | 11–15 hours |
| [26. Old Release Cleaner](26-old-release-cleaner/) | Shared layers, safe deletion | 11–15 hours |
| [27. Offline Install Bundle](27-offline-install-bundle/) | Packaging for a machine with no internet | 14–20 hours |
| [28. Secret Rotation Across Services](28-secret-rotation-across-services/) | Overlap windows, moving every consumer | 14–20 hours |
| [29. Self-Healing Service Controller](29-self-healing-service-controller/) | Wanted versus actual state, service lists | 16–24 hours |

## Suggested order

Start with 01 and follow the numbers, as later projects use earlier ideas. If you are short of time, do 01, 03 and 06: package an app, test it automatically and prove its data can return.

Projects 11 onward go further, and you can pick by interest. For containers, do 11, 12 and 17. For builds and releases, do 13, 14, 18 and 19, then 23, 24 and 27. For running a service day to day, do 15, 16, 22, 25 and 28. For storage cleanup and self-repair, do 26 and 29. For safe data changes and recovery, do 20 and 21.

[See all categories](../README.md)
