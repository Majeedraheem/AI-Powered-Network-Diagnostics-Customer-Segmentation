# architecture

Proposed design: Fabric pipelines orchestrate ingestion and notebooks; OneLake stores Bronze, Silver and Gold tables. Persist model outputs before calling Azure OpenAI. Validate recommendations before publishing. Critical failures block affected stages; retries resume from validated checkpoints.

**Status:** Planned; not implemented.
