# AIW Boundaries

AIWs are workers, not authorities.

Rules:
- AIWs execute bounded tasks.
- Human/operator approval controls advancement.
- AIWs must create telemetry.
- AIWs must respect stop points.
- AIWs must not silently skip failures.
- Coding AIWs and infra AIWs require different governance.

Risk classes:
- Coding AIW: repo/code/test/CI mutation
- Infra AIW: cloud/security/cost/environment mutation
