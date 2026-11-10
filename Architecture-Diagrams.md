# Architecture Diagrams

## 1. Financial System

```mermaid
flowchart TD
    CLIENT["Client"]
    API["API Gateway"]
    AUTH["Authentication"]
    RISK["Risk Engine"]
    PAY["Payment Engine"]
    LEDGER["Ledger"]
    BANK["Bank Adapter"]
    SETTLE["Settlement"]
    RECON["Reconciliation"]
    AUDIT["Audit"]

    CLIENT --> API
    API --> AUTH
    AUTH --> RISK
    RISK --> PAY
    PAY --> LEDGER
    PAY --> BANK
    BANK --> SETTLE
    SETTLE --> RECON
    RECON --> AUDIT
```

## 2. Transaction State Machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> VALIDATED
    VALIDATED --> PENDING_AUTHORIZATION
    PENDING_AUTHORIZATION --> AUTHORIZED
    PENDING_AUTHORIZATION --> CANCELLED
    AUTHORIZED --> PROCESSING
    PROCESSING --> SUBMITTED
    SUBMITTED --> PENDING_PROVIDER
    PENDING_PROVIDER --> SUCCEEDED
    PENDING_PROVIDER --> FAILED
    PENDING_PROVIDER --> UNKNOWN
    UNKNOWN --> SUCCEEDED
    UNKNOWN --> FAILED
    SUCCEEDED --> REVERSAL_PENDING
    REVERSAL_PENDING --> REVERSED
```

## 3. Hybrid QKD-PQC

```mermaid
flowchart TD
    API["Financial API"]
    PQC["Post-Quantum Cryptography"]
    QKD["Quantum Key Distribution"]
    KMS["Key Management"]
    HSM["Hardware Security Module"]
    AES["AES-256 Encryption"]
    PAYMENT["Payment Processing"]

    API --> PQC
    PQC --> KMS
    QKD --> KMS
    KMS --> HSM
    HSM --> AES
    AES --> PAYMENT
```

## 4. Software Engineering Lifecycle

```mermaid
flowchart TD
    A["Requirements"]
    B["Architecture"]
    C["Development"]
    D["Unit Testing"]
    E["Integration Testing"]
    F["Security Testing"]
    G["Staging"]
    H["Approval"]
    I["Production"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```
