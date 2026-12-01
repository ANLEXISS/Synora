# SYNORA documentation

This index separates current entry points, technical references, validation evidence and historical material. A document being present does not by itself qualify a feature or a production deployment; use the status language in each document and the current validation report.

## Start here

| Document | Purpose |
|---|---|
| [Architecture](ARCHITECTURE.md) | Current service boundaries, data ownership and communication flows |
| [Getting started](GETTING_STARTED.md) | Supported local build, test and development workflow |
| [Validation report](VALIDATION_REPORT.md) | Reproduced results, failures, maturity and qualification limits |
| [Hardware architecture](HARDWARE.md) | Hardware choices, prototype evidence and unqualified assumptions |
| [Historical archive](archive/README.md) | Superseded reports retained through immutable Git revisions |

## Core, state and intelligence

| Document | Scope |
|---|---|
| [Cognitive snapshot V1](cognitive-snapshot-v1.md) | Snapshot contract and boundaries |
| [Cognitive Triple MLP V1](cognitive-triplet-mlp-v1.md) | Cognitive model contracts, not production qualification |
| [Intelligence V1](intelligence-v1.md) | Redacted intelligence state and web surface |
| [MLP trace V1](mlp-trace-v1.md) | Trace contract and exposure rules |
| [Non-vision foundations](nonvision-v1-foundations.md) | Software-only contracts, harness and maturity |
| [Universal Store V1](universal-store-v1.md) | Store ownership and persistence behavior |
| [V1 store authority](v1-store-authority.md) | Canonical state authority |
| [OEM/ODM foundation](oem-odm-v1.md) | Product packaging boundary and model registry |

## Platform, connectivity and security

| Document | Scope |
|---|---|
| [Boot health check](boot-healthcheck.md) | Startup health command and status model |
| [Connectivity agent](connectivity-agent.md) | `synora-connect` responsibilities |
| [Connectivity architecture](connectivity-architecture.md) | Network foundation and constraints |
| [Discovery V1](discovery-v1.md) | External ingress and discovery boundary |
| [Runtime health](runtime-health.md) | Degraded modes and runtime status |
| [Authentication](security-auth.md) | Accounts, sessions and authentication controls |
| [Network security](security-network.md) | Network trust and filtering design |

## Vision and hardware

| Document | Scope |
|---|---|
| [Edge/vision compute split](edge-vision-compute-split-v1.md) | Placement of edge and central workloads |
| [Face gallery enrichment](face-gallery-enrichment-v1.md) | Status and safety boundary |
| [Vision Evidence V1](vision-evidence-v1.md) | Evidence contract and redaction rules |
| [Vision worker](vision-worker.md) | Worker protocol and runtime behavior |
| [External vision suites](vision-v1-external-suites.md) | Optional suite readiness and prerequisites |

## Validation and qualification evidence

These documents describe bounded test or audit work. They do not override the [current validation report](VALIDATION_REPORT.md).

| Document | Scope |
|---|---|
| [Central E2E harness V1](central-e2e-harness-v1.md) | Harness composition and scenario contract |
| [Cognitive runtime benchmark](cognitive-runtime-benchmark-v1.md) | Bounded benchmark method and limits |
| [J1 data erasure](j1-data-erasure-v1.md) | Coordinated erasure qualification |
| [J2 camera qualification](j2-camera-qualification.md) | Simulated camera evidence and hardware limits |
| [RTMPose RK3588 audit](rtmpose-rk3588-audit.md) | Runtime/model audit, not device qualification |
| [Vision media harness](vision-media-harness-v1.md) | Media fixture harness |
| [Le2i pose harness](vision-pose-le2i-harness-v1.md) | Bounded external pose fixture coverage |

## Maintenance rule

Add new documents only when they define a durable contract, operating procedure or reproducible validation boundary. Update an existing canonical document for ordinary progress. Move superseded milestone narratives to Git history and record them in the [archive index](archive/README.md) instead of keeping parallel “final” documents in the active tree.
