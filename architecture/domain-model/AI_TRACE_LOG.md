# Entity: AI_TRACE_LOG

## Description
Operational observability record for AI executions across the platform. Captures minimal sanitized diagnostics, structured-output validation, latency, token usage, and failure paths without becoming the authoritative domain audit trail or a store for unrestricted source content.

## Attributes

| Attribute | Type | Constraints | Description |
|-----------|------|-------------|-------------|
| `id` | UUID | PK | Unique identifier |
| `agent_type` | ENUM | NOT NULL | `skill_profiling`, `advisory_fit`, `material_analysis`, `skill_gap_guidance`, `contributor_matching` |
| `trigger_entity_id` | UUID | NOT NULL | ID of the entity that triggered the agent |
| `trigger_entity_type` | ENUM | NOT NULL | `user`, `application`, `contribution_request` |
| `input_payload` | JSONB | NULLABLE | Sanitized input sent to agent |
| `output_payload` | JSONB | NULLABLE | Structured output from agent |
| `confidence_category` | ENUM | NULLABLE | `high`, `medium`, `low` where the feature contract permits confidence |
| `model_used` | VARCHAR(50) | NULLABLE | e.g. `gpt-4o`, `claude-3-haiku` |
| `prompt_tokens` | INTEGER | NULLABLE | Input token count |
| `completion_tokens` | INTEGER | NULLABLE | Output token count |
| `latency_ms` | INTEGER | NULLABLE | Execution time |
| `status` | ENUM | NOT NULL | `success`, `partial`, `failure` |
| `error_message` | TEXT | NULLABLE | Error details on failure |
| `retrieved_sources` | JSONB | NULLABLE | RAG sources retrieved |
| `created_at` | TIMESTAMP | NOT NULL | Created |

## Business Rules

1. **Not Domain Authority**: Current business state is owned by NestJS domain tables; operational traces are not replayed to reconstruct it.
2. **Minimal and Sanitized**: No credentials, secrets, unrestricted private evidence, raw Project/Request Material, full prompts containing source content, or unnecessary full-record copies.
3. **Purpose Scoped**: Retrieved-source identifiers respect the current audience and Analysis Set; raw embedded content is not exported for unrelated evaluation or search.
4. **Retention Aware**: Material deletion purges raw content and derived embeddings; non-content correlation and outcome metadata may remain.
5. **Failure Tracking**: Failed executions may be correlated for bounded retry and debugging without turning failure into an Application outcome.
6. **Provider Optionality**: External observability export is configuration- and privacy-policy-dependent, not a domain requirement.

## PRD: NFR-006, NFR-007, NFR-008
