---
title: Designing your Apache Iceberg lakehouse on Google Cloud
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=f_lDkeNOxIQ
video_id: f_lDkeNOxIQ
published: '2026-12-02'
duration: '3:16'
topics:
- infra-cost
- ai-security
relevance: 1
status: active
superseded_by: []
---

# Designing your Apache Iceberg lakehouse on Google Cloud

[![Designing your Apache Iceberg lakehouse on Google Cloud](../assets/thumbs/f_lDkeNOxIQ.webp)](https://www.youtube.com/watch?v=f_lDkeNOxIQ)

**Google Cloud Tech** · 2026-12-02 · 3:16 · relevance 1/5 · [Watch on YouTube](https://www.youtube.com/watch?v=f_lDkeNOxIQ)

## Summary

A short Google Cloud Tech explainer by Brad Miro on the architectural building blocks for an Apache Iceberg lakehouse on Google Cloud. It walks through four pillars: GCS bucket configuration, the lakehouse runtime catalog (Iceberg REST endpoint), compute choice between BigQuery and Managed Service for Apache Spark, and IAM roles. The takeaway is that with a shared REST catalog and the right IAM roles, BigQuery and Spark can read and write the same Iceberg tables concurrently with ACID consistency.

## Key insights

- Store Iceberg data and metadata in regional or dual-region GCS buckets for business-critical workloads, enable soft delete, and use hierarchical namespace buckets when you need high initial QPS or atomic folder renames.
  - _Relies on:_ Google Cloud Storage soft delete; hierarchical namespace buckets support atomic folder renames _(as of 2026-12-02)_
- The lakehouse runtime catalog exposes a standard Apache Iceberg REST catalog endpoint. Spark and BigQuery can then discover tables without manual syncing.
  - _Relies on:_ Apache Iceberg REST catalog endpoint; lakehouse runtime catalog _(as of 2026-12-02)_
- You can opt in to automatic table management for background compaction and garbage collection, and enable credential vending for fine-grained authorization.
  - _Relies on:_ automatic table management: compaction, garbage collection; credential vending _(as of 2026-12-02)_
- BigQuery and Managed Service for Apache Spark can write to the same Iceberg tables concurrently with ACID consistency. BigQuery adds optimized Iceberg vectorization plus smart partitioning and clustering.
  - _Relies on:_ BigQuery; Managed Service for Apache Spark _(as of 2026-12-02)_
- Recommended IAM role pairings: admins get BigLake Admin plus Storage Admin. Readers get BigLake Viewer plus Storage Object Viewer, or Storage Object User with credential vending. Writers get BigLake Editor plus Storage Object User.
  - _Relies on:_ BigLake Admin; BigLake Viewer; BigLake Editor; Storage Admin; Storage Object Viewer; Storage Object User _(as of 2026-12-02)_

## Tools, models & APIs mentioned

- **Apache Iceberg** (framework)
- **Google Cloud Storage** (product)
- **BigQuery** (product)
- **Managed Service for Apache Spark** (product)
- **Lakehouse runtime catalog** (product)
- **Apache Iceberg REST catalog** (protocol)
- **BigLake** (product)

## How this applies to AX / design systems

This barely applies: it is data-lakehouse infrastructure content. At most, the 'four pillars plus role matrix' structure is a tidy pattern for a developer-portal getting-started page.

_Relevance 1/5: This is data-platform infrastructure guidance with no bearing on agentic UX, design systems, Web Components or developer-portal design._

## Best moments

- [0:32](https://www.youtube.com/watch?v=f_lDkeNOxIQ&t=32s): GCS bucket configuration recommendations
- [1:03](https://www.youtube.com/watch?v=f_lDkeNOxIQ&t=63s): Lakehouse runtime catalog and Iceberg REST endpoint
- [2:05](https://www.youtube.com/watch?v=f_lDkeNOxIQ&t=125s): IAM role matrix for admins, readers and writers
