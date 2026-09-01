A collection of pages explaining the toolset **Loss Adjustment KB**!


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
