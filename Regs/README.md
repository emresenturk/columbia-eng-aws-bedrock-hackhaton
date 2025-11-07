# FinAI Guardian – Regulatory Corpus (OpenSearch-friendly)
Upload this entire `regs/` folder to your S3 bucket (e.g., s3://<bucket>/regs/) and run a Bedrock KB ingestion job.
These files are short, single-topic chunks to improve RAG quality. Not legal advice.

## Contents
- /categories: short summaries of SEC/FINRA/OCC areas
- /checklists: reviewer checklists
- /snippets: one-idea rule cards (fast retrieval)
- /disclosures: approved disclaimer templates
- /examples: good/bad rewrite pairs
- /rules-jsonl: optional machine-readable rule records
- INDEXING_NOTES.md: hints for chunking/ingestion
