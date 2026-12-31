# Backend

Build the part of an app that users do not see: APIs, databases, queues, and background jobs. This path suits you if you like data, rules, and making things reliable. You start with a small API and finish with systems that recover from crashes.

## Before you start

You should know one programming language. You need a way to run a server, a place to save data, and a tool that sends HTTP requests. Everything runs on your own computer.

## Projects

Projects run from 01 to 60, roughly from easier to harder.

### Start here

| Project | What you’ll build or practice | Time |
| :--- | ---: | ---: |
| [01. Task Management API](01-task-management-api/) | Build an API that saves and updates tasks. | 4–6 hours |
| [02. Library Catalog API](02-library-catalog-api/) | Search, sort, and return results one page at a time. | 4–6 hours |
| [03. Exchange Rate Cache](03-exchange-rate-cache/) | Reuse recent results and refresh old ones. | 5–8 hours |
| [04. Report Job Queue](04-report-job-queue/) | Run work in the background and recover after a restart. | 8–12 hours |
| [05. Seat Reservation API](05-seat-reservation-api/) | Keep two requests from booking the same seat. | 6–10 hours |

### More API practice

| Project | What you’ll build or practice | Time |
| :--- | ---: | ---: |
| [06. Short Link Service](06-short-link-service/) | Create short links, handle link expiry, and count visits. | 6–10 hours |
| [07. Reading Progress Sync API](07-reading-progress-sync-api/) | Accept progress from several devices and settle older updates. | 6–10 hours |
| [08. Shared Shopping List Feed](08-shared-shopping-list-feed/) | Send list changes to clients as they happen. | 8–12 hours |
| [09. CSV Import Validator](09-csv-import-validator/) | Check a large file in sections and report bad rows with their line numbers. | 6–9 hours |
| [10. Thumbnail Processing Service](10-thumbnail-processing-service/) | Resize images in a queue and report which sizes are ready. | 8–12 hours |
| [11. Weekly Summary Scheduler](11-weekly-summary-scheduler/) | Run saved jobs at the right local time and recover missed runs. | 8–12 hours |
| [12. API Usage Meter](12-api-usage-meter/) | Count requests by account and reset usage at the right time. | 7–10 hours |
| [13. Search Autocomplete Service](13-search-autocomplete-service/) | Rank common prefixes and check that updates reach the index. | 8–11 hours |
| [14. Notification Preference Router](14-notification-preference-router/) | Match each message with the channels a user chose. | 8–11 hours |
| [15. Document Version Store](15-document-version-store/) | Save revisions and let clients read or restore a specific version. | 8–12 hours |
| [16. Ticket Number Allocator](16-ticket-number-allocator/) | Give out unique numbers while many workers request them together. | 8–12 hours |
| [17. Inventory Movement Ledger](17-inventory-movement-ledger/) | Track stock movements and calculate current stock from the record. | 8–11 hours |
| [18. Audit Log Query Service](18-audit-log-query-service/) | Store change records and page through them in a stable order. | 8–12 hours |
| [19. Webhook Delivery Service](19-webhook-delivery-service/) | Send demo events, retry failures, and show what was delivered. | 10–14 hours |
| [20. Service Status Collector](20-service-status-collector/) | Gather sample service results and report outages without duplicate alerts. | 10–14 hours |

### Jobs, storage, and data flow

| Project | What you’ll build or practice | Time |
| :--- | ---: | ---: |
| [21. Media Upload Session Service](21-media-upload-session-service/) | Resume an interrupted file upload and link its parts in order. | 8–12 hours |
| [22. Database Change Feed](22-database-change-feed/) | Let clients read changes from a saved position and catch up after a restart. | 8–12 hours |
| [23. Distributed Rate Limiter](23-distributed-rate-limiter/) | Share one request limit across several server instances. | 7–11 hours |
| [24. Feature Rollout Service](24-feature-rollout-service/) | Keep users in stable rollout groups and record flag changes. | 6–9 hours |
| [25. Package Metadata Registry](25-package-metadata-registry/) | Publish versions and resolve version ranges against a small catalog. | 6–9 hours |
| [26. Data Export Streamer](26-data-export-streamer/) | Stream a large dataset and stop work when the client disconnects. | 7–11 hours |
| [27. Public Dataset Snapshot Service](27-public-dataset-snapshot-service/) | Keep named versions of a dataset and compare changes between them. | 6–9 hours |
| [28. Background Workflow Runner](28-background-workflow-runner/) | Run tasks in order and keep going from the last saved step after failure. | 8–12 hours |
| [29. Priority Work Queue](29-priority-work-queue/) | Let urgent jobs run first while giving older jobs a fair chance. | 6–10 hours |
| [30. Waitlist Offer Service](30-waitlist-offer-service/) | Offer a newly free spot to the next person and expire unused offers. | 8–12 hours |
| [31. Periodic Billing Simulator](31-periodic-billing-simulator/) | Run subscription periods against fake data and prevent duplicate invoices. | 8–12 hours |
| [32. Multi-Tenant Settings Service](32-multi-tenant-settings-service/) | Manage separate settings for several teams and track changes. | 8–12 hours |
| [33. Metrics Rollup Service](33-metrics-rollup-service/) | Combine measurements into time windows and handle late records. | 8–12 hours |
| [34. Outbox Event Publisher](34-outbox-event-publisher/) | Save a data change and its event together so the event can be sent later. | 8–12 hours |
| [35. Backup and Restore Verifier](35-backup-and-restore-verifier/) | Restore a sample database and compare row counts and key totals. | 8–12 hours |
| [36. Read Replica Lag Lab](36-read-replica-lag-lab/) | Build a test service that shows and handles delays between copies. | 10–14 hours |
| [37. API Schema Upgrade Lab](37-api-schema-upgrade-lab/) | Keep old clients working while introducing a new record format. | 8–12 hours |
| [38. Streaming File Deduplication Service](38-streaming-file-deduplication-service/) | Recognize repeated files and release saved copies when they are unused. | 10–14 hours |
| [39. Location Radius Search API](39-location-radius-search-api/) | Find nearby points and compare search speed across many records. | 8–12 hours |
| [40. Message Replay Service](40-message-replay-service/) | Replay missed demo events from a saved position without redoing completed work. | 10–14 hours |

### Systems that run across services

| Project | What you’ll build or practice | Time |
| :--- | ---: | ---: |
| [41. Batch Data Reconciliation Service](41-batch-data-reconciliation-service/) | Compare two source files and report missing or conflicting records. | 10–14 hours |
| [42. Flash Sale Stock Simulator](42-flash-sale-stock-simulator/) | Reserve stock under load and release holds that expire. | 12–16 hours |
| [43. Service Dependency Health Monitor](43-service-dependency-health-monitor/) | Separate a failed service from the ones that only depend on it. | 12–16 hours |
| [44. Event-Sourced Order Timeline](44-event-sourced-order-timeline/) | Rebuild order state from saved events and check that replay gives the same result. | 12–16 hours |
| [45. Reliable Cache Update Pipeline](45-reliable-cache-update-pipeline/) | Keep cached views in sync with database updates and recover from missed messages. | 12–18 hours |
| [46. Cross-Service Trace Viewer API](46-cross-service-trace-viewer-api/) | Group logs for the same request across several sample services. | 12–18 hours |
| [47. Distributed Task Lease Service](47-distributed-task-lease-service/) | Let one worker claim work for a short time and recover abandoned leases. | 12–16 hours |
| [48. Order Return Coordinator](48-order-return-coordinator/) | Keep product, stock, and refund simulation steps in sync when one fails. | 14–20 hours |
| [49. Traffic Replay Test Harness](49-traffic-replay-test-harness/) | Replay saved sample requests against two versions and compare behavior. | 12–18 hours |
| [50. Fault-Tolerant File Processing Service](50-fault-tolerant-file-processing-service/) | Retry partial batches and keep a record of files that need manual review. | 14–20 hours |
| [51. High-Volume Leaderboard Service](51-high-volume-leaderboard-service/) | Handle frequent score updates and return rankings with stable ties. | 12–18 hours |
| [52. Tenant Data Move Simulator](52-tenant-data-move-simulator/) | Move one team's demo data between storage partitions while requests continue. | 14–20 hours |
| [53. Durable Event Broker Lab](53-durable-event-broker-lab/) | Store events, track reader positions, and recover after a broker restart. | 14–22 hours |
| [54. Replicated Key-Value Store Lab](54-replicated-key-value-store-lab/) | Read and write data across copies and explain what happens when one goes offline. | 16–24 hours |
| [55. Distributed Job Orchestrator](55-distributed-job-orchestrator/) | Schedule connected jobs and recover when workers quit mid-run. | 16–24 hours |
| [56. Multi-Region Catalog Simulator](56-multi-region-catalog-simulator/) | Track changes across regions and show how conflicting edits settle. | 14–20 hours |
| [57. Streaming Analytics Pipeline](57-streaming-analytics-pipeline/) | Report live totals while handling duplicate and late events. | 14–20 hours |
| [58. Large Event Store Migration](58-large-event-store-migration/) | Move event formats in stages and compare old and rebuilt views. | 16–24 hours |
| [59. Verifiable Data Migration Service](59-verifiable-data-migration-service/) | Copy a live demo dataset, check both versions, and switch reads in stages. | 18–26 hours |
| [60. Order Processing Reliability Lab](60-order-processing-reliability-lab/) | Tie together stock, simulated payments, and fulfillment while testing partial failures. | 18–28 hours |

[See all categories](../README.md)
