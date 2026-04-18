# vdbx

**Vector DataBase X.** An open-source database engine for the post-von-Neumann hardware era, unifying relational, vector, RAG and analytical workloads in a single engine.

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-v0.1%20draft%20spec-orange.svg)](#status)
[![Docs](https://img.shields.io/badge/docs-83%20pages%20EN%20%7C%2086%20pages%20FR-green.svg)](#documentation)
[![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](#contributing)

> *Numbers that can be reproduced, or they do not count.*

---

## Status

v0.1 is a **specification, not code**. 170 pages of design docs published for public review before any implementation begins. That is deliberate: design published before the code can be attacked and revised; design published after is just marketing.

The reference implementation work begins at v0.3 (targeted 2026 Q4), after the spec has been reviewed by the community.

If you are looking for something to `git clone && make`, you are too early. If you are looking for something to read, critique, and help shape before the first line of code is written, you are exactly on time.

## Quick links

| What you want | Where to go |
|---|---|
| Read the full spec (EN) | [`docs/en/vdbx_complete_en.pdf`](docs/en/vdbx_complete_en.pdf) |
| Read the full spec (FR) | [`docs/fr/vdbx_complete_fr.pdf`](docs/fr/vdbx_complete_fr.pdf) |
| Start with the vision | [`docs/en/vdbx_manifesto_en.pdf`](docs/en/vdbx_manifesto_en.pdf) |
| Read the PR/FAQ annex (Amazon Working Backwards) | [`docs/en/vdbx_prfaq_en.pdf`](docs/en/vdbx_prfaq_en.pdf) |
| File a comment or objection | [GitHub Discussions](../../discussions) |
| Propose a change | [RFC process](#rfc-process) |

## What is vdbx

The modern RAG production stack typically composes 5 or 6 services: a relational database for business data, a vector store for embeddings, a keyword search engine for hybrid retrieval, a reranker, an LLM inference server, and glue code to hold it all together. Each of these systems was designed for a different purpose, each has its own storage layer, its own consistency model, its own operational surface. The stack works, but it wastes bandwidth shuttling data between services, duplicates state, and forces application teams to solve integration problems that should not exist.

vdbx is a single engine that does all of this natively:

- Full ACID relational core (Postgres wire protocol)
- Native vector retrieval (HNSW, IVF+PQ, ColBERT late interaction)
- Hybrid keyword+vector search as a planner-native operation
- Fused RAG pipeline: `retrieve / rerank / generate` as SQL primitives
- Shared, transactionally-invalidated KV-cache for LLM serving
- Heterogeneous query execution across CPU, GPU, DPU and computational storage
- Built for disaggregated memory (CXL 3.0) from day one

## Architecture: the 8 bricks

The engine is built as 8 architectural bricks that compose cleanly. Each brick has a defined interface with the others, so a single brick can be redesigned or replaced without rewriting the rest.

1. **Native vector engine.** HNSW for recall-optimized workloads, IVF+PQ for scale, DiskANN for out-of-core, ColBERT late interaction as a first-class operator.
2. **Fused RAG pipeline.** `RETRIEVE`, `RERANK` and `GENERATE` are SQL primitives the planner can reorder, cache, and push down. No external orchestration layer.
3. **Shared KV-cache.** A KV-cache that lives in the shared CXL pool, is invalidated by the same transaction log that invalidates the buffer pool, and is visible to every node. LLM prefill becomes a cache hit.
4. **CXL 3.0 memory pool.** A disaggregated, pooled buffer pool that multiple nodes share. Replaces the per-node DRAM ceiling with a cluster-wide pool.
5. **DPU offload.** TLS termination, protocol decoding, and pre-filtering run on BlueField-3 class DPUs via DOCA. The host CPU never sees bytes it cannot use.
6. **Computational storage.** Selective scans, projections and top-k evaluations are pushed to NVMe 2.0 computational storage drives. PCIe becomes a result channel, not a data channel.
7. **Heterogeneous query engine.** A single LLVM-compiled planner emits code for CPU (SIMD), GPU (CUDA/ROCm), DPU (DOCA) and computational storage (vendor SDKs), with operator-level backend selection guided by a cost model.
8. **ACID core.** Full MVCC, WAL, point-in-time recovery, logical replication, and the Postgres wire protocol for drop-in client compatibility.

Details, including the exact data flows and interface contracts between bricks, live in the [Technical Specification](docs/en/vdbx_spec_partA_en.pdf).

## Documentation

The specification is delivered as four documents, available in English and French. Read them in the order below.

| # | Document | English | French | Pages |
|---|---|---|---|---|
| 1 | Manifesto, the vision and the case | [EN](docs/en/vdbx_manifesto_en.pdf) | [FR](docs/fr/vdbx_manifeste_fr.pdf) | 11 |
| 2a | Technical Specification, Part A: context and bricks 1 to 4 | [EN](docs/en/vdbx_spec_partA_en.pdf) | [FR](docs/fr/vdbx_spec_partA_fr.pdf) | 21 |
| 2b | Technical Specification, Part B: bricks 5 to 8 and self-adaptation | [EN](docs/en/vdbx_spec_partB_en.pdf) | [FR](docs/fr/vdbx_spec_partB_fr.pdf) | 16 |
| 3 | Benchmarks, methodology and validation targets | [EN](docs/en/vdbx_benchmarks_en.pdf) | [FR](docs/fr/vdbx_benchmarks_fr.pdf) | 16 |
| 4 | Ecosystem, Governance and Roadmap | [EN](docs/en/vdbx_ecosystem_en.pdf) | [FR](docs/fr/vdbx_ecosystem_fr.pdf) | 19 |
| Annex | PR/FAQ, Amazon Working Backwards applied to v1.0 | [EN](docs/en/vdbx_prfaq_en.pdf) | [FR](docs/fr/vdbx_prfaq_fr.pdf) | 11 |

Combined bundles for offline reading:

- [`docs/en/vdbx_complete_en.pdf`](docs/en/vdbx_complete_en.pdf) (83 pages)
- [`docs/fr/vdbx_complete_fr.pdf`](docs/fr/vdbx_complete_fr.pdf) (86 pages)

## Who this is for

vdbx is a serious systems project. Meaningful engagement requires deep expertise in at least one of the areas below. If you work on any of these every day, the specification will repay the time you spend on it, if only by letting you point out where it is wrong.

- **Database internals.** MVCC, WAL, transaction management, buffer pool design, cost-based query optimization.
- **Vector retrieval and IR.** HNSW, IVF, product quantization, late interaction, hybrid retrieval, learned sparse representations.
- **LLM serving.** vLLM, TGI, KV-cache design, prefill/decode separation, continuous batching, speculative decoding.
- **Memory systems.** CXL 3.0 fabric, memory pooling, coherence, disaggregation, tiering.
- **DPU programming.** BlueField-3, DOCA, network offload, crypto offload, programmable data planes.
- **Computational storage.** NVMe 2.0, programmable SSDs, storage-side execution, device-host cost models.
- **Query compilation.** LLVM, IR design, operator code generation, vectorized execution.
- **Learned systems.** Learned indexes, ML-driven cardinality estimation, adaptive query optimization.
- **Distributed systems.** Consensus protocols, distributed transactions, failure recovery.
- **SQL and wire protocols.** PostgreSQL wire compatibility, SQL semantics, driver design.

You do not need expertise in every area. You need expertise in at least one, and the willingness to defer to others on theirs.

## Why vdbx

The long version is in the [Manifesto](docs/en/vdbx_manifesto_en.pdf). The short version is three claims:

1. **The current stack is an artifact of historical layering, not of design.** When each piece was built, the piece next to it did not yet exist. Nobody sat down and said "let us compose these six specific services". The stack is what is left after each project filled the gap in front of it.

2. **The hardware available in 2026 is not the hardware these systems were designed for.** CXL memory pooling, DPU programmability, and computational storage all invalidate assumptions that were baked into the 2015 to 2020 generation of database engines. A system designed for this hardware from scratch can do things a system adapted to it cannot.

3. **Honesty about the first two points is rare.** Vendors of each component have a commercial interest in claiming their layer is the right layer. An open-source project with no commercial entity behind it has the freedom to say the composition is wrong.

## What vdbx is not

We believe in being explicit about limitations. Some are permanent trade-offs, some are "not yet at v1.0", all are documented.

- **vdbx is not a pure OLTP database.** For 100% transactional workloads with no vector, analytical or RAG component, use Postgres.
- **vdbx is not a petabyte-scale analytical warehouse.** For TB to PB analytical-only workloads, use Snowflake, BigQuery or Databricks.
- **vdbx does not serve LLMs.** Integrate with an external vLLM or TGI instance. Serving models well is a full project of its own.
- **vdbx is not fast at cold start.** The learned statistics, plan cache and KV-cache all need runtime observations before reaching steady state. Expect tens of minutes to an hour before warm-cache performance.
- **vdbx is not done.** v0.1 is a spec. v1.0 is targeted for 2028 Q3. What happens between now and then is documented in the [Roadmap](docs/en/vdbx_ecosystem_en.pdf).

## Roadmap

| Version | Target | Milestone |
|---|---|---|
| v0.1 | 2026 Q2 | Draft specification (this) |
| v0.3 | 2026 Q4 | Reference implementation starts (single node, HNSW only, no CXL/DPU/CS) |
| v0.5 | 2027 Q2 | Single-node alpha (HNSW + IVF+PQ, fused RAG, SQL core, benchmarks harness) |
| v0.7 | 2027 Q4 | Cluster beta (CXL pool sharing, distributed transactions, failover, DPU start) |
| v0.9 | 2028 Q1 | Performance validation (all 4 substrates integrated, full benchmark suite) |
| v1.0 | 2028 Q3 | Production release (conformance suite, managed services available) |

Dates will slip. When they do, they will slip in public, with a written explanation. Silent slippage is a failure mode this project explicitly rejects.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full workflow (reporting, RFCs, DCO sign-off, review process). Security reports go through [`SECURITY.md`](SECURITY.md), not the public issue tracker.

Four things the project needs at v0.1:

1. **Technical review.** Read the spec, find what is wrong, tell us. Open a discussion, file an issue, or submit an RFC.
2. **Implementation contributors.** Engineers willing to write code against a spec that may still change, in a domain that is harder than most.
3. **Early production partners.** Organizations willing to run pre-v1.0 code in real settings, with the understanding that they are helping validate the design rather than consuming a finished product.
4. **Community builders.** Documentation authors, meetup organizers, translators, integration maintainers. The work that is less visible than core engineering but without which no project succeeds.

The contributor path is described in [Chapter 6 of the Ecosystem document](docs/en/vdbx_ecosystem_en.pdf): **read, report, contribute, maintain**. Not everyone needs to climb to the top; the project is healthier when most participants are in the middle rungs.

### RFC process

Significant changes go through a lightweight RFC process modeled on the Rust RFC mechanism. See [Chapter 3 of the Ecosystem document](docs/en/vdbx_ecosystem_en.pdf) for the full lifecycle. Short version: open a pull request with a markdown file in `rfcs/` using the [RFC template](rfcs/0000-template.md), discuss it publicly, wait for the final comment period, and either have it accepted by the TSC or withdrawn.

Not every change needs an RFC. Bug fixes, typo corrections, and changes that compose cleanly with existing behavior go through standard pull requests.

### Code of conduct

Be professional. Be specific. Argue with ideas, not with people. Assume good faith. The full [Contributor Covenant](CODE_OF_CONDUCT.md) applies.

### DCO, not CLA

All commits require a `Signed-off-by:` line attesting that you have the right to submit the code under the project's license. The same mechanism used by the Linux kernel. No CLA is required and no CLA will be introduced. The project cannot be relicensed without asking every contributor individually, and that is a feature, not a limitation.

## Governance

Five layers with clearly separated scopes of authority:

- **Community.** Anyone. No formal authority, but cumulative influence.
- **Contributors.** Merged PR authors. Merge rights on specific areas.
- **Committers.** Broad merge authority, elected by the TSC.
- **Technical Steering Committee.** 7 members, 2-year rotating terms, approves major RFCs, resolves technical disputes.
- **Trademark owner.** A non-profit foundation holding the `vdbx` trademark, with a charter that makes Apache 2.0 licensing irrevocable.

Full governance model in [Chapter 2 of the Ecosystem document](docs/en/vdbx_ecosystem_en.pdf).

## License

[Apache License 2.0](LICENSE). Includes explicit patent grant. No CLA, DCO instead. The foundation charter makes this licensing commitment irrevocable: vdbx cannot be relicensed to a more restrictive license, ever.

## Community

- **GitHub Discussions:** for general conversation, questions, ideas.
- **Issue tracker:** for bug reports and feature requests (use the templates).
- **Matrix:** `#vdbx:matrix.org` for real-time chat (link after v0.1 review period).
- **Mailing list:** `vdbx-dev@` for announcements and security disclosures (link after v0.1 review period).

## Citing vdbx

If you cite this specification in academic work:

```bibtex
@misc{vdbx2026,
  title        = {vdbx: Vector DataBase X, an open-source database engine for post-von-Neumann hardware},
  author       = {The vdbx Project},
  year         = {2026},
  howpublished = {\url{https://github.com/<org>/vdbx}},
  note         = {v0.1 draft specification}
}
```

## Acknowledgements

This project builds on decades of work by others. The architecture owes explicit intellectual debts to: the PostgreSQL project (for the wire protocol, for MVCC, for what production-quality open source looks like), the HyPer and Umbra research lineage (for compiled query execution), the vector retrieval community (HNSW, IVF+PQ, ColBERT, DiskANN authors), the CXL Consortium, the NVIDIA BlueField team and the DOCA ecosystem, the NVMe 2.0 standards body, and the many open-source RAG and LLM serving projects whose limitations in composition motivated this design.

Errors in the specification are our own.

---

*This README covers v0.1 draft specification. Updates will be published alongside each release, with the full history preserved in Git.*
