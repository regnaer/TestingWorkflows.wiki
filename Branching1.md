# Unified Agile Branching, Deployment, Testing, & Delivery Strategy

## Overview

This strategy provides a unified approach for branching, deployment, testing, and delivery across multiple teams and repositories, focusing on consistent agile delivery and quality assurance. It supports parallel work on multiple releases, ensures all code is validated per the Definition of Done within each sprint, and allows for flexibility in branching approaches across teams while maintaining organizational consistency.

---

## 1. Repository & Team Structure

| Repository | Main Owners | Cross-Team Usage | Purpose                            |
|------------|-------------|------------------|------------------------------------|
| UI         | A, B, C     | All Teams        | Frontend & Docs                    |
| Services   | -           | All Teams        | Shared backend services            |
| Tool 1     | Team A      | Support, Overlap | Functional Area 1                  |
| Tool 2     | Team B      | Support, Overlap | Functional Area 2                  |
| Tool 3     | Team C      | Support, Overlap | Functional Area 3                  |
| APIM       | APIM Group  | All Teams        | API Management, Org-wide           |

---

## 2. Branching Strategy Principles

- **Branch Naming:**  
  - Feature: `feature/{issue-key}-{short-description}`
  - Release: `release/{version}`
  - Hotfix: `hotfix/{issue-key}-{short-description}`
  - Integration: `integration/{purpose}`
- **Commit Messaging:**  
  - Format: `[ISSUE-KEY] Short, imperative summary`
  - Reference GitHub issues for traceability
- **Release Naming:**  
  - Use GitHub Milestones: `{year}.{quarter}.{release-num}` (e.g., `2025.Q2.1`)
- **Consistency:**  
  - All teams follow above conventions even if branching model varies.

---

## 3. Branching Models by Team

| Team    | Repo Focus | Branching Model             | Notes                  |
|---------|------------|-----------------------------|------------------------|
| Team A  | Tool 1, UI, APIM | Modified Oneflow           | Feature → Release → Main|
| Team B  | Tool 2, UI, APIM | Modified Oneflow           | Same as Team A         |
| Team C  | Tool 3, UI, APIM | Trunk-Based Development     | Feature → Main         |
| Support | All        | Follows repo’s chosen model  | Enables pipelines      |

---

### **Mermaid: Unified Branching Overview**
```mermaid
flowchart TD
  subgraph Main
    MainBranch(Main)
  end
  subgraph Release
    ReleaseBranch(Release Branch)
  end
  FeatureBranch(Feature Branch)
  HotfixBranch(Hotfix Branch)
  IntegrationBranch(Integration Branch)
  
  FeatureBranch -- PR/MR --> MainBranch
  FeatureBranch -- PR/MR --> ReleaseBranch
  HotfixBranch -- PR/MR --> ReleaseBranch
  ReleaseBranch -- PR/MR --> MainBranch
  IntegrationBranch -- PR/MR --> MainBranch
```

---

## 4. Environment Progression

| Env         | Purpose                                  | Deployment Method         | Test Focus                   | Rollback           | Update from Main      |
|-------------|------------------------------------------|--------------------------|------------------------------|--------------------|-----------------------|
| Local       | Individual dev, rapid feedback           | Local build/run          | Unit, local integration      | Local git reset    | Frequently, always before push |
| Dev 1/2     | Shared integration, team collab          | CI/CD auto-deploy        | Integration, smoke           | Revert PR/branch   | Before merge to main/release   |
| QC          | Definition of Done, story sign-off       | CI/CD auto-deploy        | Manual, E2E, regression      | Revert PR/branch   | Before merge to release        |
| Pre-Prod    | Final UAT, release validation            | CI/CD auto-deploy        | UAT, performance, sec tests  | Rollback release   | Only release branches          |
| PROD        | End user access, production              | CI/CD auto-deploy        | Smoke, canary, monitoring    | Hotfix/rollback    | Only from release branch       |

---

## 5. Branching & Delivery Flow

### **Feature Development (per User Story/Sprint)**
- **Branch:** `feature/{issue-key}-{desc}`
- **Scope:** May span multiple repos; create corresponding feature branches across affected repos.
- **Testing:**  
  - Unit and integration tests required before merge.
  - Code merged into Dev 1/Dev 2 for integration.
- **Definition of Done:**  
  - Story passes all checks in QC environment before sprint end.

### **Release Preparation**
- **Release Branch:** Created from main at start of release cycle.
- **Feature Freeze:** Only critical fixes merged after freeze.
- **Sign-off:** All stories must be validated and signed off in QC.
- **UAT:** Deployed to Pre-Prod for user acceptance.

### **Hotfixes**
- **Branch:** `hotfix/{issue-key}-{desc}` from main or release branch.
- **Testing:** Same as regular features, expedited to QC/Pre-Prod/Prod.

---

## 6. Parallel Releases & Multi-Release Story Handling

- **Milestone Assignment:** Each issue/story linked to one or more release milestones in backlog.
- **Branching:** If a story affects multiple releases (e.g., Tool1 & UI), create corresponding feature branches and PRs to each target branch (main/release).
- **Testing:** All affected branches must pass testing in QC before merging to release.

---

## 7. Example Delivery Table

| Activity         | Branch Type     | Repo(s)      | Env(s) Progression          | Testing                 | Merge Target(s)        |
|------------------|----------------|--------------|-----------------------------|-------------------------|------------------------|
| New Feature      | feature/       | Tool1, UI    | Local → Dev1 → QC           | Unit, Integration, E2E  | Release/Main           |
| Bug Fix          | hotfix/        | Tool2        | Local → Dev2 → QC → PreProd | Unit, Regression, UAT   | Release/Main           |
| Release Prep     | release/       | Services     | Dev1/2 → QC → PreProd       | Regression, UAT         | Main                   |
| Critical Patch   | hotfix/        | APIM         | Local → Dev1 → QC → Prod    | Unit, Integration, Smoke| Release/Main           |

---

## 8. Delivery & Testing Best Practices

- **Agile Practices:**  
  - All code for a story must be testable and deliverable within the sprint, even for future releases.
  - Use PR/MR templates enforcing checklists for tests, docs, and linkage to issues.
  - Automated checks required before merge to shared branches.
- **Testing Gates:**  
  - QC is the only environment where sign-off is accepted for sprint completion.
  - Pre-Prod holds final UAT before Prod deployment.
- **Consistent Rollback:**  
  - Use revert/release rollback scripts for each environment.
- **Documentation:**  
  - Update docs alongside code in UI repo and relevant service/tool repo.

---

## 9. Visual Delivery Pipeline

```mermaid
graph LR
  A[Feature Branch] --> B[Dev1/Dev2]
  B --> C[QC]
  C --> D[Release Branch]
  D --> E[Pre-Prod]
  E --> F[Prod]
  subgraph Rollback
    F --> |If Failure| E
    E --> |If Failure| D
    D --> |If Failure| C
  end
```

---

## 10. Governance

- **Branch, Commit, Release naming standards enforced via GitHub Actions and PR templates**
- **Milestone and issue linkage enforced via GitHub automation**
- **Support Team maintains delivery pipelines and ensures consistency**

---

## 11. Special Notes

### Team Notification for Merge Readiness

- When a feature, fix, or release branch is ready to be merged into an environment (Dev, QC, Pre-Prod, or Prod), the responsible developer or team should:
  - **Tag the relevant pull request(s) or issue(s)** with a standardized label such as `ready-for-merge-{env}` (e.g., `ready-for-merge-qc`).
  - **Notify the team via the common communication channel** (e.g., Slack, Teams, or email group), tagging the relevant stakeholders (e.g., `@qcteam`, `@devops`, or the feature owner).
  - **Update the GitHub Project board** to move the card/story to a "Ready for [Env]" column if such columns exist.
  - **Add a checklist item or comment to the PR/issue** noting the intended environment and the planned merge time, to ensure visibility and traceability.

### QC Team Testing Readiness

- **QC team should only begin testing** after:
  - The feature branch has been successfully deployed to the QC environment.
  - The PR/issue is labeled as `ready-for-qa` or `ready-for-merge-qc` and the team has been notified.
  - All automated checks for the branch have passed and the deployment to QC is confirmed (e.g., via CI/CD status or deployment bot message in the team channel).
- **QC testers must confirm** that the acceptance criteria and Definition of Done are met in the QC environment before sign-off.

### Team C & Trunk-Based Development for Tool 3

- **Team C can continue to use Trunk-Based Development for Tool 3** without conflict by:
  - Maintaining a `main` branch as the single integration branch, with short-lived feature branches merged rapidly.
  - Ensuring any code that is not ready for release is either kept on a feature branch or guarded with “incomplete” code patterns (since feature flags are not yet available).
  - Aligning release cycles for Tool 3 with the main branch cut for releases, so that only completed, tested, and signed-off work is present in `main` at release time.
  - Using the same branch naming, commit message conventions, and notification practices as other teams for consistency.
  - Actively participating in cross-team syncs to avoid integration drift, especially when Tool 3 changes overlap with UI or shared components.
  - Team C should coordinate with the Support team and other teams when a major release is planned, to ensure that the trunk’s state is stable and ready for release branch creation or deployment.

---

## 12. Supporting Tables

### Example Branch Naming

| Branch Type   | Example Name                    |
|---------------|---------------------------------|
| Feature       | feature/1234-login-enhancement  |
| Release       | release/2025.Q2.1               |
| Hotfix        | hotfix/4567-api-timeout         |
| Integration   | integration/perf-test           |

### Example Commit Message

| Commit Message Format                 |
|---------------------------------------|
| [1234] Add OAuth login to UI          |
| [4567] Fix API timeout in Tool2       |

---

## 13. Summary

This strategy provides the flexibility for teams to use their preferred branching models while maintaining organizational consistency through naming, testing, and delivery governance. It ensures agile best practices, full testability per sprint, and supports overlapping and parallel release cycles. Notification and coordination processes ensure that all teams are aware of code readiness, and that quality assurance happens at the correct stage. Team C’s use of Trunk-Based Development is preserved, with safeguards to prevent integration issues and maintain alignment with overall product delivery.
