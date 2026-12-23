# Sahil Pai

Computer Science undergraduate at The University of Texas at Austin,
graduating December 2027.

I'm interested in distributed systems, data infrastructure, and
applied machine learning. I enjoy building systems that remain
reliable under failure and evaluating how they perform in practice.

Currently seeking Summer 2027 software engineering and AI/ML internships.

## Featured Projects

### Ledgerline — Usage Metering & Billing for AI APIs

**Python · SQL · Apache Spark · Kafka · Apache Iceberg · PostgreSQL · FastAPI · Docker · Azure**

A usage-metering and billing platform for simulated AI API traffic,
designed to handle duplicate requests, delayed events, malformed
records, and processing failures without compromising billing accuracy.

#### Architecture

```mermaid
flowchart TD
    A[AI API Gateway Simulator] --> B[Kafka]
    B --> C[Spark Batch Processing]
    B --> D[Spark Structured Streaming]
    C --> E[Apache Iceberg / MinIO]
    E --> F[Deduplication and Billing]
    F --> G[Invoice Publication]
    G --> H[PostgreSQL]
    D --> H
    H --> I[FastAPI]
```

#### Engineering Highlights

- Separated asynchronous live usage counters from authoritative
  billing records.
- Implemented deterministic deduplication and conflict resolution
  using tenant-scoped event identities.
- Enabled reproducible invoice corrections using Iceberg snapshots
  and versioned pricing.
- Validated crash recovery and event replay using automated
  failure-injection tests.
- Reconciled processed usage against independently generated
  ground truth.

#### Benchmark Results

| Metric | Result |
|---|---:|
| Logical API requests | 5,000,000 |
| Incoming event records | 5,424,633 |
| Duplicate deliveries collapsed | 374,246 |
| Malformed records quarantined | 50,387 |
| Usage groups reconciled | 19,995 |
| Mismatched groups | 0 |
| Combined batch processing time | 218.57 seconds |

Measured on a single Azure VM with 4 vCPUs and 32 GiB RAM using
Spark local mode and a local-disk Iceberg warehouse.

Separately verified the containerized Kafka, Spark, Iceberg,
MinIO, PostgreSQL, and FastAPI workflow on a smaller synthetic
workload.

*Source code maintained in a private repository.*

---

### Progress-Aware Reading Companion

**Python · RAG · SQLite · Sentence Transformers · BM25**

A reading assistant designed to help readers recall characters,
events, and relationships without retrieving information from
chapters they have not completed.

- Combined keyword and semantic retrieval with reading-progress
  restrictions applied before ranking.
- Implemented chapter-aware ingestion, source hashing, and
  reproducible embedding storage.
- Evaluated retrieval across 36 development cases spanning two
  synthetic story variants.
- Observed future-chapter retrieval in 0/36 filtered cases,
  compared with 18/36 cases using an unfiltered baseline.

*Currently developing answer generation, citation verification,
and the reader-facing application.*

---

## Technical Skills

**Languages:** Python, C, Java, SQL, TypeScript, JavaScript

**Data & Infrastructure:** Apache Spark, Kafka, Apache Iceberg,
PostgreSQL, SQLite, Docker, Azure

**Machine Learning:** PyTorch, TensorFlow, Scikit-learn,
Hugging Face, Sentence Transformers

**Development:** FastAPI, React, Git

## Connect

[LinkedIn](YOUR_LINKEDIN_URL)
