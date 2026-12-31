# Julián Ascenzi Márquez

Backend developer focused on building reliable APIs and services with Java and Python.

I care about data consistency, meaningful tests, and systems that are easy to understand, operate, and extend. My projects combine backend development with reproducible delivery, observability, and applied machine learning.

---

## Currently

- Looking for my first backend developer role
- Open to trainee / junior positions
- Based in Buenos Aires, Argentina · Open to remote
- **Open Source & Collaborations:** 13 merged PRs across [spring-check](https://github.com/Siddardha-CH/spring-check/pulls?q=is%3Apr+author%3AJulianAscenzi) (Java) and [Lupulados](https://github.com/juanascenzi-dev/Lupulados/pulls?q=is%3Apr+author%3AJulianAscenzi) (TypeScript)
- **Quick evaluate (30s):** [Live Portfolio](https://julianascenzi.github.io/MyWebPage/) · [Resume (PDF)](https://julianascenzi.github.io/MyWebPage/CV_Julian_Ascenzi.pdf) · [LinkedIn](https://www.linkedin.com/in/julian-ascenzi/)

---

## Skills

- **Languages & Frameworks:** Java 21, Spring Boot 3 / 4, Spring Security, Spring Data JPA, Python, FastAPI
- **Frontend:** React, TypeScript
- **Data & Persistence:** PostgreSQL 17, SQL Server 2022 (T-SQL Stored Procedures), Flyway, JPA / Hibernate, transactions, concurrency control
- **Security:** JWT, Spring Security, BCrypt
- **Testing & Automation:** JUnit 5, Mockito, MockMvc, Testcontainers, pytest, Playwright, Appium, WebdriverIO, Postman / Newman, Robot Framework
- **Delivery & Infrastructure:** Docker, Docker Compose, Kubernetes (kind), Helm, GitHub Actions, GHCR, Terraform
- **Observability:** Prometheus, Grafana, Micrometer, Alertmanager, SLI / SLOs
- **ML / Data:** scikit-learn, pandas, Jupyter

---

## Open Source & Collaborations

### [spring-check](https://github.com/Siddardha-CH/spring-check) — Open Source Contributor (4 merged PRs)

Static analyzer for catching common Spring Boot pitfalls in pure Java (zero external dependencies). [View merged PRs →](https://github.com/Siddardha-CH/spring-check/pulls?q=is%3Apr+author%3AJulianAscenzi)

- [PR #17](https://github.com/Siddardha-CH/spring-check/pull/17): `private-transactional` rule detecting `@Transactional` on private methods.
- [PR #18](https://github.com/Siddardha-CH/spring-check/pull/18): `missing-valid` rule flagging missing `@Valid` annotations on `@RequestBody` parameters.
- [PR #19](https://github.com/Siddardha-CH/spring-check/pull/19): `open-requests` rule detecting overly permissive `.anyRequest().permitAll()` security configurations.
- [PR #20](https://github.com/Siddardha-CH/spring-check/pull/20): inline `spring-check:ignore` suppression comments in Java and config files.

### [Lupulados](https://github.com/juanascenzi-dev/Lupulados) — Team Collaborator (9 merged PRs)

Full-stack web application built in a pnpm TypeScript monorepo (`Express 5`, `PostgreSQL`, `Drizzle ORM`, `Zod`, `OpenAPI 3.1 / Orval`), deployed on Vercel. [Live Demo](https://lupulados-lupulados.vercel.app/) · [View merged PRs →](https://github.com/juanascenzi-dev/Lupulados/pulls?q=is%3Apr+author%3AJulianAscenzi)

- Integrated Sentry production error tracking ([PR #7](https://github.com/juanascenzi-dev/Lupulados/pull/7)).
- Fixed backend database schema constraints, validation limits, and UI duplication issues ([PR #3](https://github.com/juanascenzi-dev/Lupulados/pull/3), [PR #6](https://github.com/juanascenzi-dev/Lupulados/pull/6), [PR #8](https://github.com/juanascenzi-dev/Lupulados/pull/8)).
- Expanded domain and backend automated test coverage ([PR #9](https://github.com/juanascenzi-dev/Lupulados/pull/9)) and shipped calculator/ordering features ([PR #1](https://github.com/juanascenzi-dev/Lupulados/pull/1), [PR #5](https://github.com/juanascenzi-dev/Lupulados/pull/5)).

---

## Projects

### [StockFlow](https://github.com/JulianAscenzi/StockFlow)

Full-stack inventory and sales application for small businesses, with product and category management, stock movements, sales history, a daily dashboard, and JWT-based administrator authentication.

- **Data consistency:** transactional sales and stock updates, pessimistic locking to prevent overselling, persistent idempotency, and historical sale snapshots.
- **Testing:** 406 backend tests and 35 Playwright scenarios in the latest documented checkpoints, covering PostgreSQL integration, concurrency, rollback, and browser flows.
- **Reliability:** health probes, graceful shutdown, structured logs, Prometheus/Grafana dashboards, SLOs, error budgets, and recovery experiments in local Docker/Kubernetes environments.
- **Delivery:** GitHub Actions tests OCI images before publishing to GHCR with SBOM/provenance; Helm deployments use image digests.
- **Cloud design:** Terraform for AWS ECS Fargate, ALB, and RDS, with static validation and mock tests. AWS infrastructure has not been provisioned.

`Java 21` · `Spring Boot 4` · `React` · `TypeScript` · `PostgreSQL` · `Flyway` · `Docker` · `Kubernetes` · `Helm` · `Terraform`

[Release v1.0.0](https://github.com/JulianAscenzi/StockFlow/releases/tag/v1.0.0) · [Architecture](https://github.com/JulianAscenzi/StockFlow/blob/main/docs/ARCHITECTURE.md) · [Test evidence and project status](https://github.com/JulianAscenzi/StockFlow/blob/main/docs/STATUS.md) · [Reliability experiments](https://github.com/JulianAscenzi/StockFlow/blob/main/docs/KUBERNETES.md)

### [MobileBank QA Suite](https://github.com/JulianAscenzi/mobilebank-qa-suite)

Backend banking simulator and end-to-end QA Automation suite built with **Spring Boot 3.4, Java 21, SQL Server 2022, and a mobile-first Web UI**.

- **Backend & SQL Integrity:** JWT-secured REST APIs, SOAP/WSDL endpoints (`/ws/accounts`), `X-Correlation-ID` tracing, atomic T-SQL stored procedures (`SERIALIZABLE`, `UPDLOCK, ROWLOCK`), daily limit enforcement, and BOLA authorization validation.
- **Automated Verification:** 29 backend tests (JUnit 5, Mockito, MockMvc, Testcontainers with SQL Server), 80 Postman/Newman REST & SOAP assertions, 9 Playwright mobile-viewport E2E flows (`Pixel 7` & `iPhone 14`), and Appium + WebdriverIO Page Object Model.
- **Diagnostics & QA Documentation:** Python structured log latency analyzer (`p50`/`p95`/`max`), Master Test Plan, RTM, and reproducible bug reports.

`Java 21` · `Spring Boot 3` · `SQL Server 2022` · `Appium` · `WebdriverIO` · `Playwright` · `Postman / Newman` · `Testcontainers` · `Python`

### [OrderFlow RPA](https://github.com/JulianAscenzi/orderflow-rpa)

Browser automation for processing CSV and Excel orders through a local FastAPI portal.

- **Workflow:** validates each row, submits valid orders in Chromium, and verifies the portal's confirmation.
- **Safe reruns:** SQLite enforces unique order IDs so rerunning an input file preserves previously submitted orders.
- **Audit trail:** records row-level outcomes in a JSONL journal and an Excel report, with screenshots for browser failures.
- **Testing:** pytest covers core behavior and runs the CSV and Excel workflows end to end against the same database.

`Python` · `Robot Framework` · `Playwright` · `FastAPI` · `SQLite` · `pytest`

### [Churn Prediction](https://github.com/JulianAscenzi/churnPrediction)

End-to-end machine learning project that predicts telecom customer churn using the Telco Customer Churn dataset, with a reproducible training/evaluation workflow and a FastAPI service for inference.

- **Training:** data cleaning, encoding and scaling, a stratified train/test split, and a Random Forest classifier with balanced class weights.
- **Evaluation:** accuracy, precision, recall, F1, and a confusion matrix to assess performance on imbalanced data.
- **Inference:** a saved model artifact bundles the preprocessing metadata needed to process new customers consistently.
- **API:** `POST /predict` returns a churn prediction and probability, with Pydantic input validation, a health endpoint, and interactive OpenAPI documentation.
- **Testing:** data-processing tests use small synthetic DataFrames and run without downloading the dataset.

`Python` · `scikit-learn` · `FastAPI` · `Pydantic` · `pandas` · `pytest` · `Jupyter`

### [BugSnap QA](https://github.com/JulianAscenzi/bugsnap-qa)

Manifest V3 browser extension for QA and Frontend teams that captures reproduction steps, console errors, failed network requests, and local screenshots.

- **Privacy & minimal permissions:** uses `activeTab`, `scripting`, and `storage` with on-demand injection and local sanitization of PII, tokens, and URLs.
- **Diagnostics & export:** isolated `MAIN` world hook captures failed `fetch`/`XHR` (`4xx`/`5xx`) requests and exports reports to Markdown, JSON, or a Playwright test draft.
- **Testing:** strict TypeScript, Vite, ESLint, 8 Vitest unit tests, and GitHub Actions CI.

`TypeScript` · `Manifest V3` · `Vite` · `Vitest` · `Playwright` · `GitHub Actions`

---

## Contact

[Live portfolio](https://julianascenzi.github.io/MyWebPage/) · [Personal website repository](https://github.com/JulianAscenzi/MyWebPage)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-JulianAscenzi-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/julian-ascenzi/)
