# SaMD Cybersecurity Evidence Spine

**Bridging the last mile between engineering evidence and regulatory documentation.**

A deterministic, zero-LLM, Git-native evidence compilation approach for connected medical software devices and FDA Section 524B / 510(k) readiness.

## Overview

Medical-device development relies on specialized systems for engineering, cybersecurity, verification, risk management, and regulatory documentation.

These systems serve important purposes and often operate as authoritative systems of record within their respective domains.

As software development and security workflows become increasingly automated, opportunities emerge to improve how evidence moves between these systems and downstream regulatory documentation processes.

**The opportunity is not necessarily to generate more evidence. It is to make better use of evidence already being generated.**

The SaMD Cybersecurity Evidence Spine explores this last-mile integration opportunity.

It demonstrates how structured engineering evidence can be collected, validated, cross-referenced, and transformed into consistent regulatory documentation without replacing existing engineering tools or quality management systems.

The approach emphasizes:

- Deterministic processing.
- Traceability across evidence records.
- Reproducible release artifacts.
- Git-native auditability.
- Offline execution without LLM dependencies.
- Human review and regulatory accountability.

> **Implementation note:** This repository documents the evidence model, workflow, and representative outputs. The underlying Python evidence compiler is maintained privately and is not included in this repository. See [Interested in the Evidence Compiler?](#interested-in-the-evidence-compiler).

> **Project independence:** This is an independent exploration using fictional sample data. It does not represent or describe the systems, processes, or practices of any current or former employer.

---

## Why This Exists

Modern medical-device software development involves multiple specialized tools and workflows.

For cybersecurity-related regulatory documentation, relevant evidence may originate from:

- Software Bill of Materials (SBOM) generators.
- Software composition analysis and vulnerability scanners.
- Static application security testing (SAST).
- Threat modeling and architecture documentation.
- Issue trackers and risk management systems.
- CI/CD pipelines and verification results.
- Quality management and regulatory documentation systems.

Each system contributes valuable information.

The integration opportunity lies in connecting these outputs into a coherent, traceable evidence package while preserving the authority of the original systems.

This project explores a lightweight approach to that integration.

### The Last-Mile Evidence Workflow

```mermaid
flowchart TD
    A["Engineering and Security Activities"] --> B["Existing Systems of Record"]

    B --> C["SBOM / SCA"]
    B --> D["CI / Verification Results"]
    B --> E["Issue / Risk Tracking"]

    C --> F["Evidence Spine"]
    D --> F
    E --> F

    F --> G["Validate and Cross-Reference"]
    G --> H["Generate Evidence Package"]
    H --> I["Engineering / QA / RA Review"]
    I --> J["Regulatory Documentation"]

    F -.-> K["Reduce Repetitive Preparation"]
    K -.-> L["Recover Engineering Capacity"]

    style F fill:#166534,color:#fff
    style L fill:#166534,color:#fff
```

The Evidence Spine acts as an integration layer.

It does not replace engineering systems of record, regulatory processes, or quality management systems.

Its purpose is to support a more consistent and reproducible flow of evidence between them.

---

## Design Principles

### 1. Preserve Existing Systems of Record

Engineering and regulatory teams already rely on specialized tools.

The Evidence Spine is designed to consume structured exports from these systems rather than replace them.

### 2. Deterministic Auditability

Plain CSV interfaces, stable ordering, and SHA-256 digests support reproducible outputs and readable Git diffs.

### 3. Offline Execution

The reference approach uses Python standard-library tooling without requiring LLM prompts, SaaS uploads, or external network calls during evidence compilation.

### 4. Fail-Closed Validation

Defined policy checks can detect:

- Broken foreign-key relationships.
- Missing end-of-support dates.
- Unlinked verification references.
- Incomplete evidence relationships.
- Unapproved release exceptions.

Validation failures prevent the compiler from reporting a successful evidence compilation.

### 5. Human-in-the-Loop Review

Automated consistency checks complement, rather than replace:

- Clinical and safety judgment.
- Cybersecurity risk assessment.
- Penetration testing.
- Independent verification.
- QA/RA review and approval.

---

## The Opportunity: Recovering Engineering Capacity

Evidence preparation is a recurring activity in regulated software development.

As teams adopt more frequent software releases, the effort associated with collecting, cross-referencing, and preparing evidence can also recur more frequently.

Automating repeatable preparation steps offers an opportunity to return engineering capacity to product development, testing, security, and reliability improvements.

### Illustrative Release Scenario

Consider a hypothetical medical software team operating on a biweekly release cadence.

The following figures are illustrative assumptions, not measured industry benchmarks or results from a particular organization.

| Activity | Manual Preparation | Automated Preparation |
|---|---:|---:|
| Evidence collection | 12 hours | 1 hour |
| Cross-referencing and validation | 8 hours | 2 hours |
| Document preparation | 6 hours | 1 hour |
| Human review and approval | 4 hours | 4 hours |
| **Total per release** | **30 hours** | **8 hours** |
| **Hours recovered per release** | | **22 hours** |

Human review and approval remain unchanged in this example.

The potential savings come from reducing repetitive evidence preparation rather than removing regulatory oversight.

### Illustrative Annual Impact

Assumptions:

- 26 releases annually.
- 30 team-hours of manual preparation per release.
- 8 team-hours with automated preparation.
- 40 team-hours of initial automation setup.

```text
Hours recovered per release = 30 - 8
                            = 22 hours

Annual gross savings        = 26 × 22
                            = 572 hours

Initial setup investment    = 40 hours

First-year net savings      = 572 - 40
                            = 532 hours

Equivalent workweeks        = 532 / 40
                            = 13.3 weeks
```

Under these assumptions, approximately **532 team-hours of engineering capacity** could be recovered during the first year.

That is equivalent to approximately 13.3 standard 40-hour workweeks.

These figures represent cumulative team-hours, not guaranteed reductions in calendar time or increases in feature delivery.

---

## How Savings Accumulate Across Releases

Evidence automation typically requires an initial investment.

Once established, the same validation and document-generation workflow can be reused across subsequent releases.

This creates an opportunity for cumulative time savings.

### Cumulative Evidence Preparation Effort

```mermaid
xychart-beta
    title "Cumulative Evidence Preparation Hours"
    x-axis "Release Number" [0, 1, 2, 4, 8, 12, 16, 20, 26]
    y-axis "Cumulative Team-Hours" 0 --> 800
    line [0, 30, 60, 120, 240, 360, 480, 600, 780]
    line [40, 48, 56, 72, 104, 136, 168, 200, 248]
```

**Series, in order:**

1. Manual evidence preparation.
2. Automated evidence preparation, including initial setup.

The difference between the two lines represents the cumulative engineering capacity recovered.

### Cumulative Savings by Release

| Release | Manual Hours | Automated Hours Including Setup | Net Hours Recovered |
|---|---:|---:|---:|
| 1 | 30 | 48 | -18 |
| 2 | 60 | 56 | 4 |
| 4 | 120 | 72 | 48 |
| 8 | 240 | 104 | 136 |
| 12 | 360 | 136 | 224 |
| 16 | 480 | 168 | 312 |
| 20 | 600 | 200 | 400 |
| 26 | 780 | 248 | **532** |

In this hypothetical scenario, the initial automation investment is recovered during the second release.

Each subsequent release contributes an additional 22 team-hours of potential savings.

These savings accumulate linearly under the stated assumptions rather than compound exponentially.

### Cumulative Engineering Hours Recovered

```mermaid
xychart-beta
    title "Cumulative Net Engineering Hours Recovered"
    x-axis "Release Number" [0, 1, 2, 4, 8, 12, 16, 20, 26]
    y-axis "Net Team-Hours" -40 --> 550
    line [-40, -18, 4, 48, 136, 224, 312, 400, 532]
```

The negative starting value represents the initial setup investment.

The line crosses zero between the first and second releases.

---

## Release Cadence and Automation Value

The frequency of software releases influences how often evidence preparation activities occur.

For teams with frequent releases, reusable evidence automation may provide greater cumulative value.

Using the same illustrative assumptions:

- 22 hours recovered per release.
- 40 hours of initial setup.
- No additional maintenance costs included.

| Release Cadence | Releases Per Year | Gross Hours Recovered | First-Year Net Savings |
|---|---:|---:|---:|
| Monthly | 12 | 264 | 224 |
| Biweekly | 26 | 572 | 532 |
| Weekly | 52 | 1,144 | 1,104 |

### Annual Capacity Recovered by Release Cadence

```mermaid
xychart-beta
    title "First-Year Net Engineering Hours Recovered"
    x-axis "Release Cadence" ["Monthly", "Biweekly", "Weekly"]
    y-axis "Team-Hours Recovered" 0 --> 1200
    bar [224, 532, 1104]
```

The model illustrates how automation can become increasingly valuable as repeatable workflows are executed more frequently.

It does not imply that automation eliminates required verification, regulatory review, or approval activities.

---

## Returning Capacity to Engineering

The objective of evidence automation is not to reduce the importance of regulatory documentation.

It is to make the preparation process more efficient while preserving traceability and accountability.

Recovered capacity can support:

- New feature development.
- Automated testing.
- Security improvements.
- Technical debt reduction.
- Reliability and observability.
- Earlier defect detection and resolution.

### Engineering Capacity Allocation

```mermaid
flowchart LR
    subgraph BEFORE["Manual Evidence Preparation"]
        A["Engineering Capacity"]
        B["Feature Development"]
        C["Evidence Collection and Assembly"]
        D["Regulatory Review"]

        A --> B
        A --> C
        A --> D
    end

    subgraph AFTER["Automated Evidence Preparation"]
        E["Engineering Capacity"]
        F["Feature Development and Quality"]
        G["Automated Evidence Processing"]
        H["Regulatory Review"]

        E --> F
        E --> G
        E --> H
    end

    C -. "Reduce repetitive work" .-> G
    G -. "Potential capacity recovery" .-> F

    style G fill:#166534,color:#fff
    style F fill:#166534,color:#fff
```

**The goal is to spend less time assembling evidence and more time advancing the product, without compromising the regulatory process.**

---

## Reference Architecture

The Evidence Spine follows four stages.

### 1. Collect: Engineering Systems to `evidence/`

CI jobs or engineers provide structured exports from existing engineering tools.

The reference model uses six CSV evidence files.

Optional inputs include:

- `requirements.csv`
- `release-context.json`

These provide additional context for requirements traceability and document rendering.

The originating tools remain the systems of record.

### 2. Validate: Evidence Compiler

The private Python compiler is designed to:

- Load structured evidence tables.
- Validate schemas.
- Enforce foreign-key relationships.
- Apply predefined policy checks.
- Check evidence completeness.
- Compute SHA-256 digests.

### 3. Generate: Evidence Package

Validated evidence is transformed into structured release artifacts.

Representative outputs include:

- `RELEASE_EVIDENCE_PACK.md`
- `waivers-and-exceptions.md`
- `validation-summary.txt`
- `attestation.json`
- `DDP_RENDERED.md`

These artifacts provide a consistent representation of evidence already captured in engineering systems.

### 4. Review and Sign-Off

Engineering, QA, and RA teams review generated documentation and exceptions through their established QMS/eQMS workflows.

The compiler supports evidence preparation and traceability.

It does not replace regulatory judgment, independent verification, or formal approval.

---

## Reference Workflow

This repository contains representative evidence inputs, documentation templates, and generated output examples.

The underlying evidence compilation engine (`harvest_evidence.py`) is maintained separately and is not distributed with this repository.

The documented workflow illustrates how engineering evidence can be:

1. Collected from existing systems.
2. Validated against defined schemas and policies.
3. Cross-referenced across requirements and verification records.
4. Transformed into consistent release documentation.
5. Reviewed through established quality processes.

The sample records under `evidence/` are fictional and represent a passing baseline release.

They are not claims about a real product, submission, or organization.

---

## Evidence Validation in Action

The Evidence Spine uses fail-closed validation to detect inconsistencies before evidence is transported into regulatory documentation.

The following demonstration shows the private Python evidence compiler identifying a validation failure and exiting with a non-zero status.

### Demonstration: Failed Evidence Validation

![Evidence validation failure demonstration](docs/assets/evidence-validation-failure.gif)

*Demonstration using fictional evidence records. The compiler detects an inconsistency and prevents successful evidence compilation.*

### Successful Evidence Transport

For an example of successful evidence validation and transportation, explore the [`report/`](report/) directory.

The folder contains representative artifacts generated from a passing baseline, including:

- `RELEASE_EVIDENCE_PACK.md`
- `waivers-and-exceptions.md`
- `validation-summary.txt`
- `attestation.json`
- `DDP_RENDERED.md`

Together, these artifacts illustrate how validated engineering evidence can be transformed into consistent, traceable documentation for downstream review.

> **Implementation note:** The Python evidence compiler is maintained privately. This repository provides fictional sample inputs, representative outputs, and demonstrations of its validation behavior.

## Measuring the Actual Return

The productivity model presented above is illustrative.

A practical evaluation should measure the effort associated with both manual and automated preparation across multiple releases.

Suggested measurements include:

1. Time spent collecting evidence.
2. Time spent validating and cross-referencing records.
3. Time spent preparing documentation.
4. Time required to resolve validation failures.
5. Ongoing automation maintenance effort.
6. Time spent on human review and approval.

### Suggested Metrics

| Metric | Purpose |
|---|---|
| Evidence preparation hours per release | Measures recurring manual effort |
| Automated validation failures | Identifies evidence consistency problems |
| Missing or broken evidence references | Measures traceability quality |
| Documentation rework hours | Tracks correction effort |
| Evidence compilation duration | Measures compiler execution time |
| Automation maintenance hours | Captures ongoing operating cost |
| Cumulative net hours recovered | Measures overall productivity return |

### Generalized Savings Model

```text
Net Hours Recovered =

    (Manual Hours per Release × Number of Releases)

  - (Automated Hours per Release × Number of Releases)

  - Initial Setup Hours

  - Ongoing Maintenance Hours
```

This provides a measurable framework for evaluating the potential return on evidence automation.

---

## Scope and Limitations

The Evidence Spine is an evidence transportation and validation approach.

It is not a replacement for:

- Engineering systems of record.
- Vulnerability management platforms.
- Risk management processes.
- Quality management systems.
- Regulatory review and approval.
- Security testing or independent verification.

It does not determine whether a medical device is safe, secure, or compliant.

Its purpose is to explore how existing engineering evidence can be transported into regulatory documentation more consistently and reproducibly.

The productivity figures in this README are hypothetical and should not be interpreted as measured results or performance guarantees.

Actual savings depend on organizational workflows, release cadence, integration effort, and ongoing maintenance requirements.

---

## Interested in the Evidence Compiler?

This repository demonstrates the evidence model, reference workflow, and representative outputs.

The underlying Python evidence compiler is maintained privately and is not included in this repository.

If you're interested in learning more about the implementation, discussing integration with your engineering workflows, or exploring potential collaboration, feel free to reach out.

---

## Project Philosophy

**Keep the systems of record. Automate the last mile. Preserve human accountability.**

The goal is not to introduce another platform that engineering and regulatory teams must maintain.

It is to explore how existing engineering investments can be connected more effectively with downstream regulatory documentation.

By making evidence transportation more consistent, reproducible, and automated, engineering teams may be able to redirect time toward product development, testing, security, and reliability.

**Less time assembling evidence. More time engineering the product.**