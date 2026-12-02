# JVM Sentinel AI

### Detect. Investigate. Diagnose. Recommend. Validate.

Goal is to buld an open-source, agentic AI-powered performance investigation platform for Java and JVM-based applications, built with Spring AI.

## Project vision

Modern observability platforms provide extensive metrics, logs, traces and alerts. However, developers still spend significant time correlating this information to identify the root cause of performance degradation.

JVM Sentinel AI aims to bridge the gap between **observability and actionable intelligence**.

The platform automatically investigates performance incidents, gathers diagnostic evidence, identifies probable root causes and provides actionable recommendations to developers.

## Project status

Under development — Proof of Concept.

## Core objectives

- Automatically detect application performance degradation.
- Trigger AI-driven investigations through monitoring alerts.
- Correlate metrics, logs, traces and JVM diagnostics.
- Identify probable root causes with supporting evidence.
- Locate potentially problematic Java classes and methods.
- Provide actionable code and configuration recommendations.
- Validate application recovery after corrective actions.
- Reduce mean time to diagnose production incidents.

## Key capabilities

| Capability | Description |
|---|---|
| Anomaly Detection | Detect abnormal application performance |
| Agentic Investigation | Dynamically select diagnostic tools |
| Root Cause Analysis | Correlate evidence across multiple data sources |
| JVM Intelligence | Investigate memory, CPU, GC and threading |
| Code Intelligence | Connect runtime issues with source code |
| Developer Recommendations | Generate actionable remediation plans |
| Incident Memory | Learn from documented historical incidents through retrieval |
| Performance Validation | Compare metrics before and after remediation |
| AI Evaluation | Measure diagnostic accuracy and reliability |

## Supported performance scenarios — planned

- CPU saturation
- Heap memory exhaustion
- Memory leaks
- Excessive garbage collection
- Thread contention and deadlocks
- Database connection pool exhaustion
- N+1 database queries
- Slow REST endpoints
- Downstream service latency
- Kafka consumer lag
- Cache performance degradation
- Application performance regressions

## Architecture

The platform separates deterministic performance monitoring from AI-driven investigation.

Prometheus and Alertmanager detect performance degradation. Spring AI orchestrates diagnostic tools, collects evidence and generates structured investigation reports.

The AI agent does not invent performance measurements or autonomously modify production systems.

## Technology stack

| Layer | Technology |
|---|---|
| Programming Language | Java 25 |
| Application Framework | Spring Boot |
| AI Framework | Spring AI |
| Agent Orchestration | Spring AI Tool Calling |
| Model Provider | OpenAI / Ollama |
| Metrics | Prometheus and Micrometer |
| Alerting | Alertmanager |
| Logging | Grafana Loki |
| Tracing | OpenTelemetry and Grafana Tempo |
| JVM Profiling | Java Flight Recorder |
| Source Code Analysis | JavaParser |
| Persistence | PostgreSQL |
| Vector Store | pgvector |
| AI Integration Protocol | MCP |
| Load Testing | Gatling |
| Microbenchmarking | JMH |
| Testing | JUnit and Testcontainers |
| Infrastructure | Docker Compose |
| CI/CD | GitHub Actions |

## Investigation workflow

1. Monitor the target Java application.
2. Detect performance degradation.
3. Receive an alert through a webhook.
4. Create an incident and investigation context.
5. Collect relevant performance metrics.
6. Generate investigation hypotheses.
7. Invoke diagnostic tools to evaluate hypotheses.
8. Correlate supporting and contradictory evidence.
9. Generate a structured root cause analysis.
10. Recommend developer actions.
11. Monitor and validate recovery.

## Example investigation

The following example illustrates the intended output using synthetic data.

**Incident:** Payment service performance degradation

**Observed metrics:**

- Throughput decreased from 1,000 to 320 requests per second.
- P95 latency increased from 150 ms to 2,400 ms.
- Database connection pool utilization reached 100%.
- Request threads were waiting for database connections.

**Probable root cause:**

Repeated database queries inside a transaction are contributing to database connection pool saturation.

**Supporting evidence:**

- Distributed traces show repeated SQL queries.
- HikariCP reports connection acquisition timeouts.
- Thread diagnostics identify blocked request threads.
- Recent source code changes introduced additional database calls.

**Recommended developer actions:**

- Investigate database queries inside loops.
- Replace repeated queries with an appropriate bulk-fetch strategy.
- Review transaction boundaries.
- Execute performance regression tests.
- Validate latency, throughput and connection pool utilization.

**Diagnosis status:** Strongly supported hypothesis, pending validation.

## AI engineering principles

- Evidence-first reasoning.
- Deterministic measurement.
- Bounded tool execution.
- Structured model responses.
- Explicit uncertainty reporting.
- Read-only diagnostic access.
- Human approval for production changes.
- Protection against prompt injection.
- Sensitive data redaction.
- Reproducible AI evaluations.

## Development roadmap

### Phase 1 — Observability foundation

- [ ] Create target Spring Boot application.
- [ ] Configure Micrometer and Actuator.
- [ ] Integrate Prometheus.
- [ ] Configure Grafana dashboards.
- [ ] Configure Alertmanager webhooks.
- [ ] Implement controlled performance fault scenarios.

### Phase 2 — AI investigation foundation

- [ ] Integrate Spring AI.
- [ ] Implement alert ingestion.
- [ ] Implement Prometheus diagnostic tools.
- [ ] Generate structured investigation reports.
- [ ] Add evidence validation.

### Phase 3 — Deep diagnostics

- [ ] Integrate application logs.
- [ ] Integrate distributed tracing.
- [ ] Implement Java Flight Recorder analysis.
- [ ] Implement source code analysis.
- [ ] Correlate deployment changes.

### Phase 4 — Agentic intelligence

- [ ] Implement iterative investigation planning.
- [ ] Implement hypothesis evaluation.
- [ ] Introduce incident memory.
- [ ] Implement RAG-based performance knowledge retrieval.
- [ ] Expose diagnostic capabilities through MCP.

### Phase 5 — Evaluation and benchmarking

- [ ] Build a labelled incident dataset.
- [ ] Measure root cause identification accuracy.
- [ ] Evaluate hallucinations and unsupported findings.
- [ ] Benchmark investigation latency and cost.
- [ ] Implement performance regression validation.

### Phase 6 — Enterprise readiness

- [ ] Implement authentication and authorization.
- [ ] Implement incident deduplication.
- [ ] Add persistent investigation workflows.
- [ ] Implement audit logging.
- [ ] Integrate developer notifications.
- [ ] Publish architecture documentation.
- [ ] Publish benchmark and evaluation results.

## Proposed success criteria

| Metric | Target |
|---|---|
| Root cause accuracy | At least 90% on controlled scenarios |
| Mean time to diagnose | Under 120 seconds |
| Evidence-backed findings | 100% |
| False positive rate | Under 5% |
| Invented measurements | Zero |

These are proposed engineering targets, not measured results.

## Getting started

Installation instructions, Docker Compose configuration and demonstration scenarios will be published as part of the initial MVP.

## Security

The platform is designed for read-only diagnostic access by default. Production remediation requires explicit human approval.

Use synthetic application data during development. Do not expose production credentials, customer information or confidential source code to external model providers.

## License

Apache License 2.0 — proposed for the initial open-source release.

## Contributing

Contributions related to Java performance engineering, observability, agentic AI, diagnostic tools and evaluation are welcome.
