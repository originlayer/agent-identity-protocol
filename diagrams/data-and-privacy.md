## Data & Privacy

```mermaid
flowchart LR
    SOURCES[Data Sources] --> ACCESS[Agent Access Request]
    ACCESS --> PERM[Permission & Classification Check]

    subgraph Consent["Consent & Authorization"]
        CONSENT[User / Owner Consent]
    end

    CONSENT --> PERM

    PERM -->|approved| PROC[Processing]
    PERM -->|denied| DENY[Access Denied]

    PROC --> STORE[Storage & Retention]
    PROC --> SHARE[Controlled Sharing]

    STORE --> AUDIT[Monitoring & Audit]
    SHARE --> AUDIT

    AUDIT --> REV[Data Access Revocation]
    REV --> ACCESS
```

