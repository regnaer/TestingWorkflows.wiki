# Storing GitHub Data in an Intermediate Database or Datalake

This guide explains how to fetch GitHub data (including **ProjectV2 fields**), store it in an intermediate database or datalake, and connect it to Power BI for analytics. Additionally, it includes enhancements to track **daily snapshots** of ProjectV2 fields to enable historical analysis.

---

## Step 1: Fetch Data from GitHub API

### 1.1. Set Up API Access
- **Personal Access Token (PAT):**
  1. Go to GitHub → **Settings** → **Developer Settings** → **Personal Access Tokens** → **Generate new token**.
  2. Select the required scopes:
     - `repo`
     - `read:org`
     - `project`
  3. Store the PAT securely in an environment variable or secret management tool (e.g., AWS Secrets Manager, Azure Key Vault).

---

### 1.2. Write a Script to Query GitHub Data
Use the GitHub GraphQL API to fetch **ProjectV2 fields** like text, number, date, single-select, and iteration fields. The script is designed to take **daily snapshots** of the fetched data.

#### Enhanced Python Script for Daily Snapshots
```python name=fetch_daily_projectv2_data.py
import requests
import psycopg2
import json
from datetime import datetime

# GitHub API and Database Settings
GITHUB_API_URL = "https://api.github.com/graphql"
TOKEN = "your_personal_access_token"  # Replace with your PAT
PROJECT_ID = "PVT_kwHOAYT8e84A0x6m"  # Replace with your Project ID
DB_SETTINGS = {
    "dbname": "your_db_name",
    "user": "your_db_user",
    "password": "your_db_password",
    "host": "your_db_host"
}

# Fetch Issues with ProjectV2 Fields
def fetch_project_issues():
    headers = {"Authorization": f"Bearer {TOKEN}"}
    query = """
    query GetProjectItemsAndIssueDetails($afterCursor: String) {
      node(id: "%s") {
        ... on ProjectV2 {
          id
          title
          items(first: 100, after: $afterCursor) {
            nodes {
              id
              fieldValues(first: 20) {
                nodes {
                  ... on ProjectV2ItemFieldTextValue { text field { name id } }
                  ... on ProjectV2ItemFieldDateValue { date field { name id } }
                  ... on ProjectV2ItemFieldNumberValue { number field { name id } }
                  ... on ProjectV2ItemFieldSingleSelectValue { name field { name id } }
                  ... on ProjectV2ItemFieldIterationValue { title startDate duration iterationId }
                }
              }
              content {
                ... on Issue {
                  id
                  number
                  title
                  state
                  createdAt
                  updatedAt
                  closedAt
                  url
                  author { login }
                  assignees(first: 10) { nodes { login } }
                  labels(first: 20) { nodes { name color } }
                  milestone { title number state }
                  repository { nameWithOwner }
                }
              }
            }
            pageInfo { endCursor hasNextPage }
          }
        }
      }
    }
    """ % PROJECT_ID

    after_cursor = None
    all_issues = []

    while True:
        variables = {"afterCursor": after_cursor}
        response = requests.post(
            GITHUB_API_URL,
            headers=headers,
            json={"query": query, "variables": variables},
        )
        if response.status_code != 200:
            print(f"Error: {response.status_code}, {response.text}")
            break

        data = response.json()
        items = data["data"]["node"]["items"]["nodes"]
        all_issues.extend(items)

        page_info = data["data"]["node"]["items"]["pageInfo"]
        if not page_info["hasNextPage"]:
            break
        after_cursor = page_info["endCursor"]

    return all_issues

# Store Issues in Database
def store_issues_in_db(issues):
    conn = psycopg2.connect(**DB_SETTINGS)
    cursor = conn.cursor()

    snapshot_date = datetime.utcnow()

    for issue in issues:
        content = issue.get("content", {})
        field_values = issue.get("fieldValues", {}).get("nodes", [])

        # Insert issue data
        cursor.execute(
            """
            INSERT INTO issues (id, number, title, state, created_at, updated_at, closed_at, url, author, repository, snapshot_date)
            VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
            ON CONFLICT (id, snapshot_date) DO NOTHING
            """,
            (
                content.get("id"),
                content.get("number"),
                content.get("title"),
                content.get("state"),
                content.get("createdAt"),
                content.get("updatedAt"),
                content.get("closedAt"),
                content.get("url"),
                content.get("author", {}).get("login"),
                content.get("repository", {}).get("nameWithOwner"),
                snapshot_date,
            ),
        )

        # Insert field values
        for field in field_values:
            if "text" in field:
                cursor.execute(
                    """
                    INSERT INTO project_fields (issue_id, field_name, field_value, snapshot_date)
                    VALUES (%s, %s, %s, %s)
                    """,
                    (
                        content.get("id"),
                        field["field"].get("name"),
                        field["text"],
                        snapshot_date,
                    ),
                )

    conn.commit()
    cursor.close()
    conn.close()

# Main Execution
if __name__ == "__main__":
    issues = fetch_project_issues()
    store_issues_in_db(issues)
    print("Daily snapshot saved to database.")
```

---

## Step 2: Store Data in an Intermediate Database

### 2.1. Choose a Database
- **Relational Databases**:
  - PostgreSQL, MySQL, or Microsoft SQL Server for structured data.
- **NoSQL Databases**:
  - MongoDB or DynamoDB for semi-structured data.

---

### 2.2. Create a Database Schema
Define tables to store the fetched data.

#### Issues Table
```sql
CREATE TABLE issues (
    id TEXT,
    number INT,
    title TEXT,
    state TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    closed_at TIMESTAMP,
    url TEXT,
    author TEXT,
    repository TEXT,
    snapshot_date TIMESTAMP,
    PRIMARY KEY (id, snapshot_date)
);
```

#### Project Fields Table
```sql
CREATE TABLE project_fields (
    issue_id TEXT,
    field_name TEXT,
    field_value TEXT,
    snapshot_date TIMESTAMP,
    PRIMARY KEY (issue_id, field_name, snapshot_date),
    FOREIGN KEY (issue_id) REFERENCES issues (id)
);
```

---

### 2.3. Write Data to the Database
Update the script to insert fetched data into the database, ensuring that snapshots are stored with their respective `snapshot_date`.

---

## Step 3: Store Data in a Datalake (Optional)

### 3.1. AWS S3
1. Use the `boto3` library to upload JSON files to an S3 bucket:
   ```python
   import boto3

   s3 = boto3.client('s3')
   s3.upload_file('project_issues.json', 'your-s3-bucket-name', 'project_issues.json')
   ```

2. Use AWS Athena to query the data directly from S3.

---

### 3.2. Google BigQuery
- Upload the JSON file to a BigQuery table for analytics.
- Use the BigQuery connector in Power BI to query the data.

---

## Step 4: Connect Power BI to the Database or Datalake

### 4.1. Connect to a Relational Database
1. Open Power BI Desktop.
2. Click **Get Data** → **PostgreSQL** (or MySQL, SQL Server, etc.).
3. Enter your database credentials.
4. Load the data tables into Power BI.

---

### 4.2. Connect to a Datalake
- **AWS S3**:
  - Use the AWS Athena connector.
- **Google BigQuery**:
  - Use the built-in BigQuery connector in Power BI.

---

### 4.3. Create Reports and Dashboards
- Use Power BI's data modeling tools to join tables (e.g., `issues` and `project_fields`).
- Build visualizations to analyze trends, project progress, and issue metrics.

---

## Benefits of This Approach
1. **Scalability**:
   - A database or datalake can handle large datasets and historical snapshots.
2. **Performance**:
   - Avoids querying the GitHub API repeatedly, reducing API usage and latency.
3. **Flexibility**:
   - Allows you to run complex queries and transformations on stored data before visualizing it in Power BI.