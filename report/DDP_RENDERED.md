# Design and Development Plan (DDP) — DentalShade Mixer Companion

- Document ID: DDP-REF-001 (Rev 1.0.0, Release v1.0.0-ref, Commit a1b2c3d)
- Regulatory Scope: FDA Section 524B / 510(k) cyber-device readiness reference
- Generated (UTC): 2026-12-24T02:44:24Z | Bundle SHA-256: 8622a8d4b07b5e0584c93def8c40c1a73406bd5274ef33fcd99bf0418b3223eb

## 1. Intended Use & Scope
Fictional benchtop software utility that maps calibrated colorimeter readings to ceramic crown shade formulas for dental lab technicians.

## 2. Architecture & Trust Boundaries
- Diagram Ref: docs/architecture/lab-shade-context.svg (SHA-256: 0000000000000000000000000000000000000000000000000000000000000000)

```mermaid
flowchart LR
  subgraph TB_APP["TB-APP: Clinical Application<br/>Internet-facing | Restricted health data"]
    TB_APP_node["auth: OIDC with MFA"]
  end
  subgraph TB_CLOUD["TB-CLOUD: Service API<br/>Internet-facing | Device identity and telemetry"]
    TB_CLOUD_node["auth: mTLS plus workload identity"]
  end
  subgraph TB_EDGE["TB-EDGE: Connected Sensor Runtime<br/>Local BLE | Configuration and therapy telemetry"]
    TB_EDGE_node["auth: Per-device certificate"]
  end
  subgraph TB_OPS["TB-OPS: Security Operations Console<br/>Internal network | Security events"]
    TB_OPS_node["auth: SSO with phishing-resistant MFA"]
  end
  TB_EDGE_node -->|"DF-001 / HTTPS / TherapyTelemetry"| TB_APP_node
  TB_APP_node -->|"DF-002 / HTTPS / DeviceIdentity"| TB_CLOUD_node
  TB_APP_node -->|"DF-003 / HTTPS / SecurityEvents"| TB_OPS_node
  TB_EDGE_node -->|"DF-004 / BLE / ConfigurationData"| TB_APP_node
```
## 3. Design & Cybersecurity Requirements (From `evidence/requirements.csv`)
| Requirement | Category | Summary | Verification | Status | Owner |
| --- | --- | --- | --- | --- | --- |
| REQ-ANOM-01 | triage | Assign disposition and approved waiver IDs to every release exception. | VER-004 | verified | qa-lead |
| REQ-SBOM-01 | sbom | Maintain complete component inventory with end-of-support dates and KEV/VEX flags. | VER-003 | verified | release-eng |
| REQ-SEC-01 | auth | Enforce RBAC and OIDC on clinical portal boundaries without unwaived anonymous access. | VER-001 | verified | sec-arch |
| REQ-SEC-02 | transport | Require TLS 1.3 across external and cross-zone telemetry data flows. | VER-002 | verified | sec-arch |

## 4. Evidence Spine Rollup (Compiled From evidence/*.csv)
| Evidence source | Records | Gate status |
| --- | ---: | --- |
| `trust-boundaries.csv` | 4 | PASS |
| `data-flow.csv` | 4 | PASS |
| `sbom.csv` | 5 | PASS |
| `unresolved-anomalies-triage.csv` | 4 | PASS |
| `verification-evidence.csv` | 4 | PASS |
| `postmarket-operations.csv` | 4 | PASS |
| Validation findings | 0 | PASS |

## 5. Open Exceptions & Waivers Requiring Sign-Off
| Type | ID | Waiver | Summary |
| --- | --- | --- | --- |
| Anomaly | ANOM-002 | WAIVER-001 | Codec issue affects an unused optional image path |
| SBOM | COMP-004 | WAIVER-001 | Quartz Codec |

## 6. Postmarket & CVD Commitments
- CVD / Intake Channel: security-advisories@example.invalid
- Patch / Update SLA: Critical/KEV within 7 days; High within 30 days
- Baseline Comparison: vs v0.9.0-ref (Updated color-profile library lifecycle entries and verified WAIVER-001 linkage.) (v1: git-based or manual diff)

## 7. Approvals & Sign-Off
| Role | Name | Approval / Signature Ref | Date (UTC) |
| :--- | :--- | :--- | :--- |
| Author / Engineering Lead | | | |
| QA / Regulatory Affairs | | | |
| Security Lead | | | |

## 8. Non-Reliance Notice
Reference wire format and drafting aid only; not legal advice, QMSR/ISO 13485 certification, or FDA clearance.