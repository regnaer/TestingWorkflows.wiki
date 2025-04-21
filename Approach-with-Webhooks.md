# Architecture Visualization: Agile Delivery Metrics Dashboard

## 1. High-Level System Architecture

```mermaid
flowchart TD
    A1["GitHub Projects & Issues\n(Data Source)"]
    A2["GitHub Actions Workflow\n(Extraction Layer)"]
    A3["SQL Database\n(Data Persistence)"]
    A4["SQL Views & Queries\n(Transformation Layer)"]
    A5A["Power BI\n(Dashboard Option 1)"]
    A5B["Custom Web App\n(Dashboard Option 2)"]

    A1 -- GraphQL API --> A2
    A2 -- ETL (Python) --> A3
    A3 -- SQL Queries --> A4
    A4 -- DirectQuery/Import --> A5A
    A4 -- API Queries --> A5B
```

---

## 2. Data Change Capture Limitations and Webhook Augmentation

### 2.1. GraphQL API Limitation for Time-in-Status

```mermaid
sequenceDiagram
    participant Extractor as ETL Script (GitHub Actions)
    participant GraphQL as GitHub GraphQL API
    participant DB as SQL Database

    Extractor->>GraphQL: Query issue fields (status, labels, etc.)
    GraphQL-->>Extractor: Current field values only (no full history)
    Note over Extractor,GraphQL: Cannot reconstruct exact historical status changes
    Extractor->>DB: Store current snapshot
```

**Note:**  
- GitHub GraphQL API only returns the current state of fields (status, labels, etc.), not a full event history.
- This makes it impossible to reconstruct precise "time in status" metrics from periodic polling alone.

---

### 2.2. Augmenting with Webhooks for Field Change Events

```mermaid
sequenceDiagram
    participant GitHub as GitHub
    participant Webhook as Webhook Receiver/Listener
    participant DB as SQL Database

    GitHub--)Webhook: Sends real-time event (issue edited, status/label changed)
    Webhook->>DB: Insert status change event (timestamped)
    Note right of DB: Accurate, real-time status event history captured
```

**Explanation:**  
- Webhooks can capture every change to issue fields (e.g., status transitions, label additions/removals) as they happen, with timestamps.
- These events can be stored in a dedicated `issue_events` or `status_history` table, enabling precise calculation of Time in Status, Cycle Time, and other workflow metrics.

---

## 3. Combined Data Ingestion Model

```mermaid
flowchart TD
    subgraph GitHub
        A1[GraphQL API] -->|Current Snapshot| A1
        A2[Webhook Events] -->|Field Changes, Real-time| A2
    end
    B[Extraction/Receiver Layer]
    C[SQL Database]
    D[Metric Calculations] -->|SQL Views/Queries| D
    E[Dashboard/BI]

    A1 -- Scheduled Poll (GitHub Actions) --> B
    A2 -- Real-time Push --> B
    B --> C
    C --> D
    D --> E
```

- **GraphQL API:** Used for regular snapshot polling of full issue/project state (good for current state, not for field history).
- **Webhooks:** Used to capture all incremental changes with timestamps (essential for accurate status history).
- **Extraction/Receiver Layer:** Handles both scheduled ETL and real-time event ingestion.
- **SQL Database:** Stores both snapshots and real-time event logs.
- **Metric Calculations:** Leverage both data sources for accuracy.
- **Dashboard:** Presents integrated, accurate metrics.

---

## 4. Data Integrity and Reconciliation

```mermaid
flowchart TD
    Snapshots["Periodic Snapshots(GraphQL Poll)"]
    Events["Real-time Events\n(Webhooks)"]
    Merge[Reconciliation/ETL Logic]
    DB[(SQL Database)]
    Metrics[Time-in-Status & Other Metrics]

    Snapshots --> Merge
    Events --> Merge
    Merge --> DB
    DB --> Metrics
```

**Note:**  
- The reconciliation layer merges periodic snapshots with real-time events, ensuring no data gaps or overlaps.
- If webhooks fail or are missed, snapshots can help "heal" the data, but with less granularity for time-in-status metrics.
- For best accuracy, both sources should be used together.

---

## 5. Summary

- **GraphQL polling**: Efficient for current state, not suitable for historical status changes or field-level audit trails.
- **Webhooks**: Essential for capturing field changes (status, labels, etc.) with timestamps, enabling precise workflow analytics.
- **Combined approach**: Ensures robust, accurate, and comprehensive metric calculations for the delivery dashboard.

---