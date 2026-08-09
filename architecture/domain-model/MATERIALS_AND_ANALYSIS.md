# Aggregates: MATERIALS AND ANALYSIS

> Final Sprint 4 stretch scope under DEC-038–039 and ADRs 0004–0005. The safe
> upload/access foundation is implemented and runtime-verified. A post-close
> v1 analysis contract now implements owner-authorized Analysis Sets/Runs,
> bounded extraction, strict provenance, private Draft Suggestions, scoped
> retrieval, entitlement checks, and explicit adoption commands.

## Material components

- **Project Material** — owner-provided document or image attached to an existing Project.
- **Request Material** — owner-provided document or image attached to one Contribution Request.
- **Material Version** — immutable file revision.
- **Material Access Grant** — revocable access for one active Project assignee to one Restricted Project Material.
- **Assignment Material** — Request Material limited to the owner and assigned contributor.

## Analysis components

- **Analysis Set** — exact owner-selected Project Material Versions authorized for one analysis.
- **Analysis Run** — explicit owner action and consent to process one Analysis Set.
- **AI Draft Suggestion** — non-authoritative private suggestion individually reviewed and adopted by the owner.

## Visibility

| Material kind | Normal audience | AI use |
|---|---|---|
| Public Project Material | Public Project viewers | Only after explicit inclusion in an Analysis Set |
| Restricted Project Material | Owner plus explicitly granted active Project assignees | Only after explicit owner inclusion in an Analysis Set |
| Public Request Material | Public Request viewers | No Advisory Fit Assessment or material-drafting use in MVP |
| Assignment Material | Owner before Assignment; owner and assignee afterward | No pre-selection Advisory Fit Assessment use |

There are no arbitrary groups or public sharing links in the MVP.

## Safe release gate

Material upload requires private object storage, authorization on every transfer, short-lived access, supported type/size limits, managed malware quarantine, visibility enforcement, revocation, deletion, and non-content audit behavior. If this foundation is incomplete, file upload and all dependent AI analysis move forward together.

## Analysis boundary

- Supported AI sources: Markdown, DOCX, and text-based PDF.
- Images, scanned PDFs, legacy DOC, encrypted/protected documents, active formats, remote links, macros, archives, spreadsheets, presentations, audio, video, and executables are outside analysis scope.
- Upload alone creates no extracted text, embeddings, or provider call.
- Owner reviews selected filenames and explicitly starts the Analysis Run.
- Document content is untrusted data and cannot direct tools or external fetching.
- Extraction is bounded and scoped to the selected Project and purpose. The v1
  slice persists request-scoped chunks and vectors under the Analysis Run;
  retrieval is limited to the exact Analysis Set.
- Raw Material content never enters public discovery, matching, model training, or Advisory Fit Assessment.
- PostgreSQL/pgvector stores the v1 retrieval vectors; the AI service receives
  only the selected, bounded source context and never owns business rows.

## Generated output

AI may suggest:

- Project title, description, technologies, category, and difficulty; and
- zero or more draft Contribution Requests with title, description, Required/Preferred Requirements, technology tags, and difficulty.

AI never authoritatively generates source-owned languages, rewards, dates, delivery terms, assignees, or publication state. Suggestions are private, clearly AI-generated, and adopted individually by an authorized owner; no AI response mutates a Project or Contribution Request automatically.

## Deletion

Deletion immediately removes platform access and future retrieval eligibility. Raw files, extracted text, and embeddings are purged asynchronously; historical suggestions may remain marked “source removed,” while only non-content material/version/correlation/deletion metadata remains in audit.

## Entitlement and limits

General safe Material access is separate from the paid `PROJECT_MATERIAL_ANALYSIS` entitlement. Sprint 4 uses seeded/demo/admin assignment and adds no checkout. Initial configurable limits are 10 MB per file, 20 Project Materials, 10 Request Materials, five documents per Analysis Set, and 250,000 extracted characters.

## References

- `CONTEXT.md`
- ADRs 0004–0005
- DEC-038–039
