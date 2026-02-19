## Economic Layer

```mermaid
flowchart LR
    OWNER[Owner Budget] -->|allocates| WALLET[Agent Wallet]
    WALLET -->|controlled spend| TX[Transactions]
    TX --> CP[Counterparties]

    WALLET -->|limits & rules| CONSTRAINTS[Constraints]
    CONSTRAINTS --> TX

    TX --> AUDIT[Audit & Reporting]

    subgraph Controls["Revocation & Safety"]
        FREEZE[Freeze Wallet]
        BLOCK[Block Transactions]
    end

    FREEZE -.-> WALLET
    BLOCK -.-> TX

    AUDIT -->|feeds risk signals| Controls
```

