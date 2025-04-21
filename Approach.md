# Architecture Visualization: Agile Delivery Metrics Dashboard

## 1. High-Level System Architecture

```mermaid
flowchart TD
    A1["GitHub Projects and Issues (Data Source)"]
    A2["GitHub Actions Workflow (Extraction Layer)"]
    A3["SQL Database (Data Persistence)"]
    A4["SQL Views and Queries (Transformation Layer)"]
    A5A["Power BI (Dashboard Option 1)"]
    A5B["Custom Web App (Dashboard Option 2)"]

    A1 -- GraphQL API --> A2
    A2 -- ETL (Python) --> A3
    A3 -- SQL Queries --> A4
    A4 -- DirectQuery/Import --> A5A
    A4 -- API Queries --> A5B
```

---

## 2. Detailed Data Extraction & Flow

```mermaid
sequenceDiagram
    participant Scheduler as GitHub Actions Scheduler
    participant Extractor as Python ETL Script
    participant GitHubAPI as GitHub GraphQL API
    participant DB as SQL Database

    Scheduler->>Extractor: Trigger ETL job (cron, e.g., every 4h)
    Extractor->>GitHubAPI: Query issues, projects, events, fields
    GitHubAPI-->>Extractor: Return JSON data
    Extractor->>DB: UPSERT issues, events, milestones, etc.
    Note right of DB: Data is now available for metrics/queries
```

---

## 3. Logical Data Model

```mermaid
erDiagram
    ISSUES {
        int id PK
        string title
        int milestone_id FK
        int assignee_id FK
        int team_id FK
        string status
        string state
        int effort
        datetime created_at
        datetime closed_at
    }
    MILESTONES {
        int id PK
        string name
        datetime due_date
    }
    TEAMS {
        int id PK
        string name
    }
    USERS {
        int id PK
        string login
        string name
    }
    ISSUE_EVENTS {
        int id PK
        int issue_id FK
        string status
        datetime changed_at
    }
    LABELS {
        int id PK
        string name
    }
    ISSUE_LABELS {
        int issue_id FK
        int label_id FK
    }

    ISSUES ||--o| MILESTONES : "belongs to"
    ISSUES ||--o| TEAMS : "owned by"
    ISSUES ||--o| USERS : "assigned to"
    ISSUES ||--o{ ISSUE_EVENTS : "has"
    ISSUES ||--o{ ISSUE_LABELS : ""
    LABELS ||--o{ ISSUE_LABELS : ""
```

---

## 4. ETL & Calculation Flow

```mermaid
flowchart TD
    ETL[GitHub Actions ETL Python Script]
    DB[(SQL Database)]
    VIEWS[SQL Views/Functions]
    BI[Power BI / Web App]

    ETL -->|Insert/Upsert| DB
    DB -->|Raw Data| VIEWS
    VIEWS -->|Metric Queries| BI
    subgraph Data Calculation
        VIEWS
    end
    subgraph Visualization
        BI
    end
```

---

## 5. Dashboard UI Concept

```mermaid
flowchart TD
    Filter[Filter Controls - Team, Milestone, Sprint, etc.]
    Burndown[Release Burndown/Burnup Widget]
    Velocity[Velocity Trend Widget]
    Forecast[Forecast Accuracy Widget]
    WIP[WIP & Ageing Items Widget]
    Cycle[Cycle/Lead Time Widget]
    Defects[Defect/Quality Metrics Widget]
    Flow[Workflow/Cumulative Flow Widget]
    Throughput[Throughput Widget]
    Reliability[Commitment Reliability Widget]

    Filter -- Filters Applied --> Burndown
    Filter -- Filters Applied --> Velocity
    Filter -- Filters Applied --> Forecast
    Filter -- Filters Applied --> WIP
    Filter -- Filters Applied --> Cycle
    Filter -- Filters Applied --> Defects
    Filter -- Filters Applied --> Flow
    Filter -- Filters Applied --> Throughput
    Filter -- Filters Applied --> Reliability
```

---

## 6. Data Refresh & Security

```mermaid
sequenceDiagram
    participant ETL as GitHub Actions ETL
    participant Secret as GitHub Actions Secrets
    participant DB as Cloud SQL Database
    participant BI as Power BI / Web App

    ETL->>Secret: Retrieve API/DB credentials securely
    ETL->>DB: Perform UPSERTs (secure connection)
    BI->>DB: Query metrics (secure connection)
```

---

## 7. Iterative Delivery Phases Overview

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title       Delivery Roadmap

    section Phase 1: Foundation & Core Metrics
    DB Setup          :a1, 2025-05-01, 3d
    ETL Script Basic  :a2, after a1, 5d
    Basic Metrics/BI  :a3, after a2, 4d

    section Phase 2: Workflow & Sprint Metrics
    Status History ETL: b1, after a3, 5d
    Sprint Metrics    : b2, after b1, 5d

    section Phase 3: Quality & Advanced Metrics
    Defect Logic      : c1, after b2, 4d
    Advanced Metrics  : c2, after c1, 5d
    Final Dash/Filters: c3, after c2, 3d
```

---

**Note:**  
- Diagrams are conceptual and can be incorporated into wiki pages, documentation, or as references for design discussions.
- The above uses Mermaid syntax, natively supported by GitHub markdown for visualizing workflows, data models, and architecture.

# Core Architecture & Technical Recommendations

## Core Architecture

A typical and robust architecture for this scenario would involve:

- **Data Source:** GitHub API (primarily GraphQL).
- **Extraction Layer:** Scheduled GitHub Actions workflow.
- **Data Persistence Layer:** Relational SQL Database (Cloud-managed recommended).
- **Transformation/Calculation Layer:** Primarily SQL Views/Queries within the database.
- **Presentation Layer:** Business Intelligence Tool (e.g., Power BI) or a Custom Web Application.

---

## Technical Recommendations Breakdown

### Data Extraction (GitHub Actions Workflow)

- **Technology:** Python 3.x running within a GitHub Actions workflow.
- **Scheduling:** Use the schedule event trigger in the workflow YAML file. Start with a reasonable frequency (e.g., every 1-4 hours, or daily depending on how real-time the data needs to be).
  - Example:  
    ```yaml
    on:
      schedule:
        - cron: '0 */4 * * *' # Runs every 4 hours
    ```
- **GitHub API Interaction:**
  - **Primary API:** Use the GitHub GraphQL API v4. It's essential for efficiently querying Projects V2 data, linked issues, custom fields, milestones, labels, assignees, and potentially issue history (events for status changes). Construct queries carefully to fetch all required fields in minimal calls.
  - **Authentication:** Use a GitHub App installed on the repository/organization or a Fine-Grained Personal Access Token (PAT) scoped with necessary permissions (repo, project:read, org:read if applicable). Store credentials securely using GitHub Actions Secrets. Avoid using classic PATs if possible.
  - **Libraries:** Use a reliable Python GraphQL client library (e.g., `gql` or `python-graphql-client`) and potentially `requests` if any REST calls are needed. `pandas` can be useful for intermediate data manipulation before DB insertion.
  - **Error Handling & Rate Limiting:** Implement robust error handling (try/except blocks) and respect GitHub API rate limits. Use GraphQL query cost analysis and implement retry logic with exponential backoff for transient API errors or rate limiting. Log execution status and errors clearly in the Action output.
  - **Scope:** The Action script will query GitHub for all relevant issues, their associated project items, custom fields (Status, Sprint, Priority, Effort, Team, etc.), milestones, labels, creation/closure dates, and potentially issue event history (for status transition timestamps needed for cycle time/time-in-status).

---

### Data Persistence (SQL Database)

- **Database Choice:** PostgreSQL (Recommended) or SQL Server.
  - **PostgreSQL:** Excellent open-source option, strong JSONB support (useful for storing raw API responses or flexible fields), mature, well-supported.
  - **SQL Server:** Good choice especially if the organization is already heavily invested in the Microsoft ecosystem, integrates seamlessly with Power BI.
- **Hosting:** Use a Cloud-Managed Service (e.g., AWS RDS for PostgreSQL, Azure Database for PostgreSQL, Azure SQL Database, Google Cloud SQL). This significantly reduces operational overhead for backups, patching, scaling, and availability.
- **Schema Design:**
  - Create tables for issues, projects, milestones, project_items, sprints (if distinct entities), labels, users (assignees/requestors), teams.
  - Crucially, include an `issue_status_history` or `issue_events` table to store timestamped status changes, fetched from the GitHub issue events timeline via GraphQL/REST. This is vital for calculating Time in Status, Cycle Time, and Lead Time accurately.
  - Use appropriate data types (timestamps, integers, text, numeric for effort points).
  - Establish foreign key relationships (e.g., `issue.milestone_id` → `milestones.id`).
  - Define indexes on commonly queried columns (IDs, timestamps, status, team, milestone).
- **Data Loading:** The GitHub Action script will connect to the database (using libraries like `psycopg2` for PostgreSQL or `pyodbc` for SQL Server) and perform UPSERT operations (INSERT new records, UPDATE existing ones based on GitHub issue ID) to keep the data synchronized. Store DB connection strings securely in GitHub Actions Secrets.

---

### Transformation & Calculation (SQL)

- **Primary Logic Location:** Implement the core metric calculation logic directly within the SQL database using:
  - **Views:** Create SQL Views to encapsulate the logic for calculating metrics like WIP count, current sprint scope, escape defects based on date ranges, etc. This simplifies queries from the presentation layer.
  - **SQL Functions/Stored Procedures (Optional):** For more complex calculations or reusable logic snippets.
  - **Window Functions:** Leverage SQL window functions for calculations like rolling averages (Velocity) or ranking.
- **Examples:**
  - **Cycle Time View:** A view joining issues and `issue_status_history` to calculate time differences between 'In Progress' and 'Done' status entries.
  - **Velocity Calculation:** A query grouping completed issues by team and sprint, summing Effort, and using window functions for the rolling 3-sprint average.
  - **Burndown Data:** A query or view generating daily snapshots of remaining work (count or effort) for active sprints or milestones.

---

### Presentation Layer (Power BI / Custom Web App)

#### Option A: Power BI (Recommended Start)
- **Connection:** Connect Power BI directly to the SQL database (PostgreSQL/SQL Server). Use DirectQuery or Import mode (Import is often better for performance if data size allows and near real-time isn't strictly needed; leverage scheduled refresh in Power BI service).
- **Data Modeling:** Define relationships within Power BI if not already perfectly mirrored by DB schema.
- **Calculations (DAX):** While most core logic is in SQL, use DAX for presentation-layer calculations, dynamic filtering responses, and complex time-intelligence functions if needed. Power Query can be used for final data shaping before visualization.
- **Visualizations:** Utilize Power BI's built-in charts (line charts for burndowns/trends, bar charts for velocity/throughput, card visuals for KPIs, tables for detailed views).
- **Interactivity:** Configure slicers and filters for Team, Milestone, Sprint, Issue Type, etc., allowing users to explore the data.

#### Option B: Custom Web Application
- **Tech Stack:** e.g., React/Vue/Angular frontend, Python (Flask/Django) or Node.js (Express) backend API.
- **Backend API:** The API queries the SQL database (leveraging the views created in step 3) and exposes endpoints for each metric or dashboard component.
- **Frontend:** Uses charting libraries (e.g., Chart.js, D3.js, Nivo) to visualize the data fetched from the backend API. Implements filter controls.
- **Effort:** Significantly higher development and maintenance effort compared to using a BI tool. Choose this only if Power BI limitations are prohibitive or a highly custom UX is mandatory.

---

### Cross-Cutting Concerns

- **Security:** Manage GitHub API credentials and database connection strings securely using GitHub Actions Secrets. Configure database firewall rules to only allow connections from necessary sources (e.g., GitHub Actions runners' IP ranges if static, or require secure connection methods).
- **Monitoring:** Monitor GitHub Actions runs for failures. Monitor database performance and resource utilization.
- **Scalability:** Cloud-managed databases offer easier scaling. Optimize SQL queries and database indexes. GitHub API rate limits are the main bottleneck for extraction – optimize GraphQL queries.
- **Data Integrity:** Emphasize consistent use of GitHub fields (labels, statuses, custom fields) by the teams. The extraction script should include validation logic where possible.

---

## Delivery Recommendation

**Phase 1 (Foundation & Core Metrics):**
- Set up the managed SQL database (PostgreSQL recommended).
- Develop the initial GitHub Action (Python) to extract core issue data (ID, title, status, state, assignee, team, milestone, effort, created/closed dates) and load it into basic issues, milestones, teams tables.
- Implement 1-2 key metrics (e.g., WIP count, basic Release Burndown by count) in Power BI connected to the database.
- **Goal:** Validate the end-to-end pipeline (Extract → Load → Visualize).

**Phase 2 (Workflow & Sprint Metrics):**
- Enhance the Action to fetch issue event history for status changes and populate the `issue_status_history` table.
- Implement Time in Status, Cycle Time, Lead Time calculations (SQL Views).
- Implement Sprint Velocity and Sprint Burndown logic.
- Add corresponding visualizations and filters in Power BI.
- **Goal:** Provide team-level workflow efficiency and sprint performance insights.

**Phase 3 (Quality & Advanced Metrics):**
- Refine logic for Escape Defects (using labels/dates).
- Implement Throughput, Commitment Reliability, Blocked Time analysis.
- Implement Release Forecast Accuracy (requires snapshotting logic).
- Finalize dashboard layout, filters, and user experience in Power BI.
- **Goal:** Deliver the full suite of required metrics with robust quality and predictability tracking.

**This iterative approach allows for delivering value early, gathering feedback, and refining the system incrementally.**

![image](https://github.com/user-attachments/assets/53fd62bb-280c-4590-9ad0-ebb29720e057)
