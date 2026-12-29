# Microservices Design Antipatterns

A practical laboratory demonstrating common microservices design antipatterns, their architectural consequences, and better design alternatives using Java and Spring Boot.

The goal of this project is to explore real-world microservices design challenges through small, independent, executable examples.

Rather than focusing only on theoretical explanations, each module will demonstrate an architectural problem, its impact, and a possible solution.

## Project Goals

- Identify common microservices design antipatterns.
- Understand the architectural consequences of poor design decisions.
- Compare problematic implementations with improved alternatives.
- Explore communication, resilience, data ownership, and reliability patterns.
- Provide practical examples suitable for technical discussions and interviews.

## Technology Stack

| Technology | Version |
|---|---|
| Java | 21 |
| Spring Boot | 4.2.1 |
| Maven | 3.10.0 (Maven Wrapper) |
| Spring Data JPA | Spring Boot managed |
| Spring MVC | Spring Boot managed |
| Spring Validation | Spring Boot managed |
| Spring Boot Actuator | Spring Boot managed |
| H2 Database | Runtime |
| JUnit 5 | Spring Boot managed |

## Project Structure

```text
microservices-design-antipatterns/
│
├── 01-distributed-monolith/
│
├── 02-chatty-communication/
│
├── 03-resilience-patterns/
│
├── 04-idempotency/
│
├── docs/
│   ├── architecture/
│   └── diagrams/
│
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

The project follows a Maven multi-module structure. Each module will contain an independent demonstration, while the root POM will centralize project configuration and dependency management.

## Architectural Scenarios

### 1. Distributed Monolith — Lack of Data Ownership

**Problem:** Microservices are deployed independently but remain tightly coupled through shared databases and dependencies.

**What we will demonstrate:**
- Shared database between services.
- Tight coupling through shared persistence structures.
- Impact of changes on supposedly independent services.

**Proposed alternative:**
- Database per service.
- Clear data ownership.
- Communication through service APIs.

### 2. Chatty Communication — Excessive Inter-Service Calls

**Problem:** Services perform too many small synchronous requests to complete a single business operation.

**What we will demonstrate:**
- Excessive inter-service communication.
- Increased latency.
- Cascading performance degradation.

**Proposed alternative:**
- Coarser-grained APIs.
- Bulk operations.
- More efficient communication strategies.

### 3. Missing Resilience Patterns

**Problem:** A service depends on another service without adequately handling failures, delays, or unavailability.

**What we will demonstrate:**
- Missing timeouts.
- Cascading failures.
- Dependency unavailability.

**Proposed alternative:**
- Timeouts.
- Circuit Breaker.
- Fallback strategies.
- Resilience4j.

### 4. Missing Idempotency

**Problem:** Repeated requests can execute the same business operation multiple times, potentially creating duplicate transactions or records.

**What we will demonstrate:**
- Duplicate requests.
- Repeated business operations.
- Problems caused by network retries.

**Proposed alternative:**
- Idempotency keys.
- Duplicate request detection.
- Safe request retries.

## Development Environment

The project is being developed and tested using:

- Java 21.
- Maven Wrapper.
- Spring Boot 4.2.1.
- Windows PowerShell.

Docker is not required for the initial demonstrations. Local development will use lightweight infrastructure such as H2 where appropriate.

## Current Development Status

**Multi-module Maven structure successfully established.**

- [x] Spring Boot project generated using Spring Initializr.
- [x] Java 21 configured.
- [x] Maven Wrapper generated.
- [x] Initial Maven build successfully verified.
- [x] Four architectural module directories created.
- [x] Documentation directories created.
- [x] Root POM configured as Maven multi-module aggregator.
- [x] Four child POMs configured with parent inheritance.
- [x] Spring Boot 4.2.1 dependency management inherited.
- [x] Resilience4j Spring Boot 4 integration configured.
- [x] Maven reactor validation successful.
- [x] Full multi-module build verified with `clean verify`.
- [ ] Implement the four Spring Boot applications.
- [ ] Add automated tests.
- [ ] Document architecture decisions and diagrams.

## Design Philosophy

This project aims to demonstrate that microservices architecture is not simply about splitting an application into smaller services.

Good microservices design requires:

- Clear service boundaries.
- Independent data ownership.
- Appropriate communication patterns.
- Resilience against partial failures.
- Reliable handling of repeated requests.
- Loose coupling and independent evolution.

Each example will focus on understanding not only *what* can go wrong, but also *why* it happens and *how* to improve the design.

---

**Project status:** Initial setup completed — architectural implementation in progress.