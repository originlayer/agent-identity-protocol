## Governance Models

```mermaid
flowchart TB
    subgraph Global["Governance Types"]
        CEN[Centralized]
        FED[Federated]
        CON[Consortium]
        PLA[Platform]
        ENT[Enterprise]
        DEC[Decentralized]
    end

    subgraph Control["Authority & Policy"]
        AUTH[Issuance & Policy Authority]
    end

    subgraph Agents["Agents"]
        AGENT[Autonomous Agents]
    end

    CEN --> AUTH
    FED --> AUTH
    CON --> AUTH
    PLA --> AUTH
    ENT --> AUTH
    DEC --> AUTH

    AUTH -->|issues identities| AGENT
    AUTH -->|sets permissions| AGENT
    AUTH -->|revokes & governs| AGENT
```

