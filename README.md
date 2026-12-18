# REST Assured API

I check whether a booking survives a full update (PUT) and whether a partial update (PATCH) leaves the other fields alone. Each test that writes data creates and removes its own booking.

## Recorded GitHub Actions run

[7 checks passed, none failed or skipped](https://github.com/mostafa-mammdouh/rest-assured-api-framework/actions/runs/50327889437) on 2026-12-18 UTC. Job duration including setup was 15s.

Three bookings start at prices of 0, 1 and 275. A fourth test requests breakfast and checks that the price, deposit, guest and dates stay the same in both the response and a fresh read.

[CI report](report.html) · [Earlier local results](local-report.html) · [Screenshot](report.png) · [Workflow runs](https://github.com/mostafa-mammdouh/rest-assured-api-framework/actions)

## Architecture

A reusable REST Assured client maps JSON to Java records. TestNG supplies prices and each case checks ownership before cleanup.

```mermaid
flowchart LR
TestNG --> Client --> Booker
Booker --> Schema --> Assertions
```

## Run from repository root

Install JDK 21 and Maven 3.9. The default server is Restful Booker. Override -Dbooker for a compatible demo. Each response must arrive in under 15 seconds. Supply the public demo login from Restful Booker documentation via BOOKER_USER and BOOKER_PASSWORD in the environment or Actions secrets. Without these values CRUD is skipped. Tests live in src/test/java/qa and the contract in src/test/resources. Use allure serve allure-results with the Allure CLI after a run.

```sh
mvn test
```

The workflow in .github/workflows runs on pushes and manual dispatch. Download its evidence artifact for that run. The checked-in report is a dated snapshot.

CI requires a complete run. A failed or skipped test fails the evidence check.
