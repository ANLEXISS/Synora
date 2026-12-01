# Security policy

Security fixes target the latest `master` commit. Synora is an engineering
prototype and is not qualified for internet-facing, safety-critical or
production deployment.

Report vulnerabilities privately through a GitHub security advisory when
available. Never publish credentials, resident or biometric data, recordings,
private network topology, model artifacts or unredacted logs in an issue.

Include the affected commit, a synthetic reproduction and the relevant trust
boundary. Component tests do not qualify hardware, models, physical actions or
the deployed system. See `docs/security-auth.md`, `docs/security-network.md` and
`docs/VALIDATION_REPORT.md` for the current technical boundary.
