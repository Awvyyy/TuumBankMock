# Transaction benchmark and coverage

Measured on 13 December 2026. [k6 run](https://github.com/Awvyyy/TuumBankMock/actions/runs/49065596518) · [JaCoCo run](https://github.com/Awvyyy/TuumBankMock/actions/runs/49065377608)

## What the API handled

| Direction | Successful | Failed | Approx. TPS | Median | p95 | p99 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Deposit | 34,477 | 0 | 1,149.23 | 5.49 ms | 13.48 ms | 20.03 ms |
| Withdrawal | 33,967 | 0 | 1,132.23 | 4.92 ms | 17.84 ms | 36.98 ms |

Both scenarios sustained over 1,100 successful responses per second. Withdrawals had the longer tail. One percent took approximately 37 ms or more, compared with 20 ms for deposits.

### Method and limits

- [Commit 4a87884](https://github.com/Awvyyy/TuumBankMock/commit/4a87884), Java 17, PostgreSQL 17 and RabbitMQ 4.1 on one four-vCPU Ubuntu GitHub-hosted runner. k6 shared the host with the application and connected on loopback.
- Eight virtual users, one account per user, €1 per request and a unique idempotency key. Each scenario ran for 30 seconds with no delay between requests. Deposits ran first. Withdrawal accounts were funded during setup.
- A success means an HTTP 200 response from `POST /transactions`. Approximate TPS divides successful responses by 30 seconds. Latencies exclude setup and reflect the transaction request only.
- These short, low-contention runs do not establish production capacity, hot-account performance or time to drain the outbox. The scenarios shared a JVM and the load generator used a closed workload. Use repeated runs on comparable hardware for regression analysis.

Run [Local k6 benchmark](https://github.com/Awvyyy/TuumBankMock/actions/workflows/benchmark.yml) manually to reproduce both cases. The workflow starts fresh services and saves the two summaries as `k6-results`.

## JaCoCo coverage

[Commit 0692d5e](https://github.com/Awvyyy/TuumBankMock/commit/0692d5e) used the same application and test sources as the benchmark. The later change fixed only the k6 setup key.

| Metric | Covered | Total | Coverage |
| --- | ---: | ---: | ---: |
| Instructions | 1653 | 1877 | 88.07% |
| Branches | 51 | 78 | 65.38% |
| Lines | 537 | 600 | 89.50% |
| Methods | 228 | 252 | 90.48% |
| Classes | 32 | 36 | 88.89% |

The build enforces 80% instruction coverage. The service package accounts for all 27 missed branches. This makes service error paths a good target for additional tests.

Each [CI run](https://github.com/Awvyyy/TuumBankMock/actions/workflows/ci.yml) displays the current counters and uploads a `jacoco` artifact. Extract it and open `html/index.html` to inspect packages and highlighted source lines. The archive also includes `jacocoTestReport.xml`.
