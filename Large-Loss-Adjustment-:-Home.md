# Harnessing Advanced Technology to Empower Loss Adjusting Expertise
Welcome to the wiki. 
Here we set out how we leverage leading-edge technology, combining high precision seek and retrieve with automated reasoning, unlocking structure and maximise your most valuable asset: your collective domain knowledge.

Complementing human judgment, our offering serves as a high-speed technical assistant. 
Decades of policy precedent, engineering data, and market standards directly at your fingertips and those of your trusted colleagues.

## Core Platform Capabilities
* Instant Information Retrieval: Access thousands of pages of complex policy wordings (MAR 91, WELCAR 2001, P&I Rules), class society standards, and technical schematics in seconds.
* Transparent Reasoning Chains: Review step-by-step, fully cited logical breakdowns for coverage analysis, deductible allocations, and subrogation paths.
* Streamlined Reporting: Generate structured, line-item reports that reduce administrative friction while maintaining total auditability and rigor.
* Knowledge Preservation: Capture and organize decades of institutional memory, ensuring our expertise remains secure, consistent, and instantly accessible across every complex claim.

# Large Loss Adjustment : The Loss Adjuster & Stakeholder Scope
This diagram defines the people - the **ACTORS**,  who interact with the toolset through the life of an insurance claim.

## The People (Actors)
**Large Loss Adjuster**: The expert who manages the claim investigation and uses the system.

**Underwriter**: The insurance providers who receive the final report to verify coverage and payouts.

**Insured**: The entity who believs they have a claim under the policy and who have suffered loss. 

## The Loss Adjuster & Stakeholder Scope
```mermaid
flowchart LR
    %% Human Actors
    LA["🧑‍💼 Large Loss Adjuster"]
    UW["🏛️ Underwriters"]
    CL["🚢 Claimants / Insured"]

    %% System Use Cases
    subgraph System ["Knowledge Platform Boundary"]
        UC1("(Upload & Index Claim Files)")
        UC2("(Query Historical Precedent)")
        UC3("(Analyze Policy Wordings)")
        UC4("(Investigate Root Cause)")
        UC5("(Calculate Indemnity)")
        UC6("(Generate Auditable Report)")
    end

    %% Interactions
    LA --> UC1
    LA --> UC2
    LA --> UC3
    LA --> UC4
    LA --> UC5
    LA --> UC6

    UC6 --> UW
    LA --> CL
```	
