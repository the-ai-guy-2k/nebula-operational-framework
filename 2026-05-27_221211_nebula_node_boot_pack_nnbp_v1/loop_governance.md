# Loop Governance

Standard delivery loops:

Loop 0 — Idea / VIBE Alignment
Loop 1 — Local MVP Build
Loop 2 — Local Automated Tests
Loop 3 — Git Commit + Push to Remote
Loop 4 — CI/CD Validation
Loop 5 — Docker Artifact Build
Loop 6 — Push Prod Artifact to Docker Hub
Loop 7 — AIQ / Terraform Infra Build
Loop 8 — Deploy Artifact to Infra
Loop 9 — Prod Validation / PAPE Established

Rules:
- Every ACI must identify the current loop.
- Every loop must have a stop point.
- AIWs should execute one loop at a time.
- Do not advance loops without explicit approval.
