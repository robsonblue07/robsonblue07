# Robson Schubert

**Founder & Principal AI Security Engineer — 34 Core Schubert**

I engineer fail-closed execution control planes, adversarial evaluation gates, and multi-tenant data isolation systems for autonomous AI agents and Model Context Protocol (MCP) infrastructure.

## Core Engineering & Security Focus

- **Deterministic Execution Authority:** Separating model reasoning from external side effects via isolated MCP/HTTP control planes, tool pinning, post-DNS SSRF defenses, and explicit `UNKNOWN` state handling.
- **Formal & Cryptographic Verification:** Rust (`#![forbid(unsafe_code)]`, Kani model checking), canonical serialization (RFC 8785), Ed25519 receipts, RFC 6962 Merkle proofs, and zero-I/O offline audit verifiers.
- **Multi-Tenant Data Isolation:** PostgreSQL 16 `FORCE ROW LEVEL SECURITY` (`NOBYPASSRLS` least-privilege roles), transactional idempotency, and deterministic PII/PAN redaction.

## Public Specifications & Reference Architectures

- [**aegis-verifier**](https://github.com/robsonblue07/aegis-verifier) — Standalone Apache-2.0 offline cryptographic verifier in Rust (`#![forbid(unsafe_code)]`) for AEGIS execution receipts: Ed25519, hybrid `Ed25519 + ML-DSA-65` (NIST FIPS 204), and RFC 6962 salted Merkle field blinding (137 tests, zero-I/O).
- **[sentinel-open-spec](https://github.com/robsonblue07/sentinel-open-spec)** — Apache-2.0 specification for canonical agent action receipts, STRIDE threat models, test vectors, and offline verification CLI.
- **[stripe-webhook-reliability-lab](https://github.com/robsonblue07/stripe-webhook-reliability-lab)** — Raw-body HMAC-SHA256 verification, replay guard, atomic transactional idempotency, monotonic state transitions, and fail-closed DLQ (18 Pytest checks).
- **[postgres-idempotent-etl-rls-lab](https://github.com/robsonblue07/postgres-idempotent-etl-rls-lab)** — Idempotent Python-to-PostgreSQL 16 pipeline enforcing `FORCE ROW LEVEL SECURITY` under restricted application roles (14 Pytest checks).
- **[b2b-invoice-pdf-extraction-lab](https://github.com/robsonblue07/b2b-invoice-pdf-extraction-lab)** — Deterministic multi-layout B2B PDF parser with strict `Decimal` financial reconciliation and fail-closed quarantine reporting (16 Pytest checks).

## Stack

`Rust` · `Python` · `PostgreSQL 16 (FORCE RLS)` · `Kani` · `MCP` · `OPA / Rego` · `FastAPI` · `Pydantic v2` · `LangGraph` · `Docker`

## Engineering Practice

- **Base:** Rio de Janeiro, Brazil (UTC-3 · US Eastern aligned)
- **Focus:** Fixed-scope Agentic & MCP Security Assessments (OWASP Agentic Top 10 / MITRE ATLAS), fail-closed execution control planes, and CI/CD security regression suites.
