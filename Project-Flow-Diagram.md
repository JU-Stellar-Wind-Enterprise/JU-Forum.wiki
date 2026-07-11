## Project Flow Screens

```mermaid
---
config:
  layout: elk
---

flowchart TD
    classDef blue fill:#f0f9ff,stroke:#38bdf8
    classDef purple fill:#f5f3ff,stroke:#a78bfa
    classDef green fill:#f0fdf4,stroke:#4ade80

    subgraph Access["Access Control"]
        A1[Login Page]:::blue --> A2{Verify University Email?}
        A2 -->|Valid| A3[Forum Home]:::purple
        A2 -->|Invalid| A4[Access Denied]
    end

    subgraph Forum["Forum Navigation"]
        A3 --> F1[Categories List]
        F1 --> F2[Topic List]
        F2 --> F3[Post Detail / Replies]
        F3 --> F4[Add Reply / Start New Topic]
    end

    subgraph UserRoles["User Roles"]
        U1[Student]:::green --> A1
        U2[Teacher]:::green --> A1
    end
```

