## Identity Flow

```mermaid
flowchart LR
    OWNER[Owner] -->|requests identity| ISSUER[Issuer]
    ISSUER -->|verifies owner & purpose| VERIFY[Verification]
    VERIFY -->|binds owner to agent| BIND[Ownership Binding]
    BIND -->|issues AIP ID| CREATE[Identity Creation]

    CREATE --> ACTIVE[Active Use]
    ACTIVE -->|policy or risk| SUSP[ Suspension ]
    SUSP -->|restore| ACTIVE
    SUSP -->|confirmed issue| REVOKE[Revocation]
    ACTIVE -->|critical incident| REVOKE
    REVOKE --> TERM[Termination]

    ACTIVE -->|ongoing checks| VERIFY
```

