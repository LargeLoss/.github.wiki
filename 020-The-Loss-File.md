# Claims Evidence Audit Architecture

## Overview
This workflow establishes a single source of truth for claim documents and evidence shared between the **Loss Adjuster** and the **Insurer**. By registering an unalterable digital signature for every incoming document, both parties maintain real-time visibility and absolute certainty regarding file provenance, arrival timing, and content integrity.

Under this model:
* **The Insured initiates the claim** by submitting the First Notice of Loss (FNOL) directly to the Insurer.
* **The Insurer introduces the Insured** to the Loss Adjuster upon appointing them to the file.
* **The Loss Adjuster communicates directly with the Insured** to collect ongoing statements, evidence, and site documentation.
* **Communications between Insurer and LA are private**, keeping internal operational data and adjusting reports distinct from public or external evidence submissions.
* **The Insured is an external contributor**—they feed data into the process but do not interact with or maintain the underlying record.

---

## Key Benefits

* **Elimination of Timing Disputes:** The exact second a document enters the system is recorded. Both the Insurer and Loss Adjuster establish simultaneous legal knowledge of the document's existence.
* **Proof of Provenance:** Every file is mapped to its exact submission vector (email header, API payload, or portal upload), confirming who provided the evidence.
* **Tamper-Evident Versioning:** Any edit, replacement, or modification to a file creates a new digital signature. The original baseline submission remains locked and verifiable.

---

## Evidence Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Insured as Insured (External Contributor)
    participant INS as Insurer
    participant SYS as Shared Transparent Record System
    participant LA as Loss Adjuster

    Note over Insured: The Insured contributes data<br/>but has no access to ledger operations.
    Note over INS, LA: Private B2B communications between Insurer & LA.

    rect rgb(240, 240, 240)
        Note over Insured, INS: 1. Claim Notification & FNOL
        Insured->>INS: Submits First Notice of Loss (FNOL) & initial claim details
        activate INS
        INS->>INS: Generates digital fingerprint for FNOL
        INS->>SYS: Registers initial FNOL Hash, Source ID, & UTC Timestamp
        deactivate INS
    end

    rect rgb(240, 240, 240)
        Note over INS, LA: 2. Instruction & Appointment (Private)
        INS->>LA: Instructs LA (Transmits FNOL, Policy Wording & Insured Details)
        activate LA
        LA->>LA: Ingests instruction package & generates policy hashes
        LA->>SYS: Registers Policy Hash & Instruction Timestamp
        deactivate LA
        activate SYS
        SYS-->>INS: Notifies Insurer that instruction package is locked
        deactivate SYS
        INS->>Insured: Introduces Loss Adjuster as appointed representative
    end

    rect rgb(240, 240, 240)
        Note over Insured, LA: 3. Direct Adjuster-to-Insured Evidence Gathering
        LA->>Insured: Requests detailed evidence (Email / API / Portal link)
        Insured->>LA: Submits site photos, damage logs, & schedules directly to LA
        activate LA
        LA->>LA: Generates digital fingerprint for new evidence
        LA->>SYS: Registers new File Hash & Timestamp under Claim ID
        deactivate LA
        activate SYS
        SYS-->>INS: Automatic Alert: New evidence locked & available to view
        deactivate SYS
    end

    rect rgb(240, 240, 240)
        Note over INS, LA: 4. Private Adjuster Reporting & Audit
        LA->>INS: Submits Private Preliminary/Final Adjusting Report
        activate INS
        INS->>SYS: Cross-references report against locked baseline evidence
        deactivate INS
        Note over INS, LA: Zero dispute on who provided what, when, or if modified.
    end