# Indexing Notes (OpenSearch Serverless via Bedrock KB)

- Keep files short and single-topic to improve retrieval quality.
- Prefer `.md`/`.txt` for reliable parsing; `kb_rules.jsonl` is optional metadata for app-side checks or ingestion if desired.
- Put all content under the same `regs/` prefix; re-run the KB ingestion job after uploads.
- Filenames are used as citation anchors in many UIs; keep them descriptive.
