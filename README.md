# REST Assured API

Verify booking contracts, authentication and a complete reservation lifecycle at prices of 0, 1 and 275.

## Recorded local run

2026-12-18 · 6 passed · 0 failed · 0 skipped · 15.33s

Restful Booker · GET, POST, PUT, DELETE · Schema and latency

[Execution report](report.html) · [Screenshot](report.png) · [Workflow runs](https://github.com/mostafa-mammdouh/rest-assured-api-framework/actions)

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
