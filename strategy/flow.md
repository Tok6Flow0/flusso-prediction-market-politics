# Prediction Market Politics: decision flow

```mermaid
flowchart TD
    A[List contracts on both venues<br/>in this category] --> B[Pair contracts by meaning]
    B --> C{Data fresh and complete<br/>on both sides?}
    C -- No --> Z[Skip the pair]
    C -- Yes --> D[AI reads both settlement rule sets]
    D --> E{Could any outcome pay both,<br/>or neither?}
    E -- Yes or unsure --> Z
    E -- No --> F[Walk both order books at your size]
    F --> G{Yes + No + fees<br/>under $1.00?}
    G -- No --> Z
    G -- Yes --> H{Already holding this question?}
    H -- Yes --> Z
    H -- No --> I[Buy Yes on one venue<br/>Buy No on the other<br/>Same quantity, both or neither]
    I --> J[Hold to settlement]
    J --> K[Exactly one contract pays $1.00]
```
