# flymearly

Independent Python developer focused on AI systems, LLM inference performance, and software reliability.

I investigate complex software behavior through source-code analysis, controlled experiments, reproducible benchmarks, and regression testing.

## Research interests

- AI agents and multi-model orchestration
- LLM inference performance and context management
- Workflow persistence and recovery
- Concurrency and data consistency
- Quantitative research systems

## Selected open-source engineering studies

The following are independent investigations of publicly reported issues in Dify. Each study distinguishes experimental findings from production validation.

### 01 · LLM Prefix Cache Performance

**Dify #44826 — Agent context compaction and prompt cache reuse**

Investigated how context compaction and historical tool-result rewriting affect prefix-cache reuse and inference latency.

- Compared request assembly across Dify 1.18.0 and 1.21.1.
- Built synthetic multi-step tool-call benchmarks.
- Measured cached tokens and time to first token using two local Ollama models.
- Observed approximately 96.6% cache reuse during append-only execution on both models.
- After the initial cleanup, clearing one additional historical tool result yielded 59.80% cache reuse on Devstral Small 2 and 0.31% on Qwen3.8 27B in the tested configuration.

**Scope:** Controlled local benchmarks using synthetic request patterns. Production behavior remains environment-dependent.

[Original issue](https://github.com/langgenius/dify/issues/44826) · [Published findings](https://github.com/langgenius/dify/issues/44826#issuecomment-8153936455)

---

### 02 · RAG Data Consistency

**Dify #38518 — Concurrent indexing and knowledge-base deletion**

Investigated how asynchronous indexing workers can leave orphaned data when a knowledge base is deleted during active processing.

- Traced asynchronous execution and storage cleanup paths.
- Developed a Python prototype with two-stage deletion, write guards, and retryable cleanup.
- Evaluated concurrent writes, partial failures, and recovery scenarios.
- Passed nine offline tests.

**Scope:** SQLite WAL and simulated storage. Distributed production behavior remains unverified.

[Original issue](https://github.com/langgenius/dify/issues/38518) · [Published findings](https://github.com/langgenius/dify/issues/38518#issuecomment-8143219550)

---

### 03 · Workflow Persistence & Recovery

**Dify #40445 — Workflow state consistency and recovery**

Investigated workflow persistence, pause-and-resume behavior, and asynchronous state transitions.

- Traced execution across service and repository layers.
- Developed a local Python patch addressing transaction consistency, concurrent human input, and pause-state cleanup.
- Validated the modified implementation against 363 unit tests across 10 test suites.
- Completed static analysis and architecture checks.

**Scope:** Local implementation and regression testing. Upstream integration and production deployment are outside the scope of this study.

[Original issue](https://github.com/langgenius/dify/issues/40445)

## Engineering approach

I approach software investigation through:

1. Defining the failure conditions.
2. Tracing the underlying execution paths.
3. Developing falsifiable hypotheses.
4. Building controlled reproduction environments.
5. Comparing alternative implementations.
6. Documenting evidence, limitations, and engineering trade-offs.

I use AI-assisted development tools for source navigation, implementation, and review while retaining responsibility for experimental design, verification, and conclusions.

## Technologies

**Development:** Python, SQLAlchemy, SQLite, Git, Linux, macOS

**AI systems:** LLM APIs, AI agents, Ollama, RAG, context management

**Engineering:** Debugging, performance benchmarking, regression testing, root cause analysis

**Data:** pandas, Streamlit, quantitative analysis

## Professional availability

Open to selected freelance projects involving Python debugging, AI systems, inference performance, and technical investigations.

[View my Upwork profile](https://www.upwork.com/freelancers/~012cd68ed756dda4b0)
