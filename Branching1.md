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


## Environment Strategy (Teams A & B - Modified OneFlow)

This strategy applies to Teams A and B for all repositories they work on (Tool 1, Tool 2, UI, Services, APIM).

| Environment      | Activity                                        | Deployment Strategy                                                                                                | Testing Strategy                                                                                                | Overall Best Practices                                                                                              | Rollback Strategy                                                                 | Updating from `main`/`release`                          |
| :--------------- | :---------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- | :------------------------------------------------------ |
| **Local Sandbox**| Initial development, unit testing, debugging    | Build & run locally (Docker Compose, local services)                                                               | Unit Tests, Local Integration Tests (mocks/stubs), Developer self-testing                                  | Commit often (Conventional Commits), Write tests alongside code, Keep features small, Pull frequently          | `git reset`, `git checkout`, `git revert`                                           | Pull latest target `release/*` before starting work. Pull `main` if no target `release/*` exists yet. |
| **Dev 1 / Dev 2**| Integration testing, Cross-feature validation   | **CI/CD:** Auto-deploy on merge to specific `release/*` branches. <br/>*(Strategy: Dev1 <- `release/current`, Dev2 <- `release/next` OR rotate single Dev)* | Automated Integration Tests, Exploratory Testing by Devs/QA, Basic E2E flows, Contract Testing (Services)  | Deploy features early via PRs to `release/*`, Monitor deployment logs, Address integration issues quickly | Re-deploy previous successful build from `release/*`, Revert merge commit & redeploy | N/A (Deploys from `release/*` branches)                |
| **QC**           | Formal QA Testing, Sprint Sign-off (DoD)        | **CI/CD:** Auto-deploy on merge to the primary `release/*` branch intended for QA.<br/>*(Strategy: QC1 <- `release/current`, QC2 <- `release/next` OR single QC)* | Formal QA (Manual/Automated E2E Test Suites), Regression Testing, Security Scans (basic), Performance (basic) | Test against acceptance criteria, Log bugs clearly, QA Sign-off on Issues meets DoD, Stable test data       | Re-deploy previous successful build from `release/*`, Revert problematic merge & redeploy | N/A (Deploys from `release/*` branches)                |
| **Pre-Production**| UAT, Final Release Validation, Prod Dry-run   | **CI/CD:** Manual trigger or auto-deploy from approved `release/*` branch (specific commit/tag).                  | User Acceptance Testing (UAT), Full Regression Suite, Security Penetration Testing, Performance Load Testing | Mimic Prod config closely, Use anonymized Prod-like data, Final stakeholder sign-off, Deploy Prod version | Re-deploy previous stable build from `release/*`, Fix forward on `release/*` branch & redeploy | N/A (Deploys from `release/*` branches)                |
| **PROD**         | End-user operation                              | **CI/CD:** Manual trigger deployment of a tagged commit on `main`.                                               | Smoke Tests (post-deploy), Ongoing Monitoring, Alerting                                                      | Zero-downtime deployment (if possible), Monitor closely post-deploy, Comms plan                               | **Rollback:** Deploy previous tagged version from `main`. **Hotfix:** Use `hotfix/*` process. | N/A (Is the source of truth - receives release merges) |

```mermaid
gitGraph
%%{ init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel': true, 'mainBranchName': 'main'} } }%%
    commit id: "v1.1.0" type: NORMAL tag: "v1.1.0" %% Represents last production state %%
    
    %% === Release 1.2 Lifecycle ===
    branch release/1.2.0
    checkout release/1.2.0
    commit id: "R1.2: Prep Branch" type: NORMAL
    commit id: "R1.2: Deployed to Dev1" type: HIGHLIGHT
    
    %% Feature A (OneFlow - Team A/B)
    branch feature/A-123
    checkout feature/A-123
    commit id: "feat(A-123): Dev Work" type: NORMAL
    commit id: "feat(A-123): Unit Tests" type: NORMAL
    checkout release/1.2.0
    merge feature/A-123 id: "R1.2: Merge PR A-123" type: NORMAL
    commit id: "R1.2: A-123 Deployed to Dev1/QC1" type: HIGHLIGHT
    
    %% Feature B (TBD Integration - Team C Tool 3)
    %% This represents the PR merging work originating from tool-3/main into the release branch
    branch feature/B-456-tool3
    checkout feature/B-456-tool3
    commit id: "feat(B-456): Tool 3 TBD Work" type: NORMAL
    commit id: "feat(B-456): Tool 3 Tests" type: NORMAL
    checkout release/1.2.0
    merge feature/B-456-tool3 id: "R1.2: Merge PR B-456 (Tool 3)" type: NORMAL
    commit id: "R1.2: A+B Deployed to Dev1/QC1" type: HIGHLIGHT %% DoD met in QC1 %%
    
    %% === Release 1.3 Lifecycle (Concurrent) ===
    checkout main %% Branch next release from main
    branch release/1.3.0
    checkout release/1.3.0
    commit id: "R1.3: Prep Branch" type: NORMAL
    commit id: "R1.3: Deployed to Dev2" type: HIGHLIGHT
    
    %% Feature C (OneFlow - Team A/B)
    branch feature/C-789
    checkout feature/C-789
    commit id: "feat(C-789): Dev Work" type: NORMAL
    checkout release/1.3.0
    merge feature/C-789 id: "R1.3: Merge PR C-789" type: NORMAL
    commit id: "R1.3: C-789 Deployed to Dev2/QC2" type: HIGHLIGHT %% DoD met in QC2 %%
    
    %% === Finalizing Release 1.2 ===
    checkout release/1.2.0
    commit id: "R1.2: Stabilization Fixes" type: NORMAL
    commit id: "R1.2: Deployed to QC1 (Final QA)" type: HIGHLIGHT
    commit id: "R1.2: Deployed to PreProd (UAT)" type: REVERSE %% Use REVERSE type for visual distinction %%
    checkout main
    merge release/1.2.0 id: "Merge R1.2 to main" type: NORMAL
    commit id: "PROD Deploy v1.2.0" type: NORMAL tag: "v1.2.0"
    
    %% === Hotfix Example ===
    checkout main
    branch hotfix/HF-001
    checkout hotfix/HF-001
    commit id: "fix(HF-001): Critical Prod Issue" type: NORMAL
    commit id: "fix(HF-001): Tested" type: NORMAL
    checkout main
    merge hotfix/HF-001 id: "Merge HF-001 to main" type: NORMAL
    commit id: "PROD Deploy v1.2.1" type: NORMAL tag: "v1.2.1"
    
    %% Merge Hotfix forward to active release branches
    checkout release/1.3.0
    merge hotfix/HF-001 id: "R1.3: Merge HF-001" type: NORMAL
    commit id: "R1.3: C+HF Deployed to Dev2/QC2" type: HIGHLIGHT
    
    %% === Continue Release 1.3 ===
    checkout release/1.3.0
    %% ... more features merge ...
    commit id: "R1.3: Stabilization & Final QA" type: HIGHLIGHT
    commit id: "R1.3: Deployed to PreProd (UAT)" type: REVERSE
    checkout main
    merge release/1.3.0 id: "Merge R1.3 to main" type: NORMAL
    commit id: "PROD Deploy v1.3.0" type: NORMAL tag: "v1.3.0"
```

---

## Environment Strategy (Team C - Modified TBD for Tool 3)

This strategy applies to Team C.

*   **For Tool 3 Repository:** Team C uses TBD internally, integrating into the release process via PRs from `tool-3/main` (or branches off it) to the target `tool-3/release/*` branch.
*   **For Shared Repositories (UI, Services, APIM):** Team C follows the **exact same OneFlow strategy as Teams A & B** described above.

| Environment      | Activity                                                    | Deployment Strategy                                                                                                                                                           | Testing Strategy                                                                                                                                    | Overall Best Practices                                                                                                                                                              | Rollback Strategy                                                                                                                                | Updating from `main`/`release`                                                                                    |
| :--------------- | :---------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Local Sandbox**| Initial development, unit testing, debugging                | Build & run locally	                                                                                                                                                        | Unit Tests, Local Integration Tests, Developer self-testing	                                                                                    | Commit often, Write tests, Keep changes small. **Tool 3:** Push to `tool-3/main` frequently (or short-lived branches merged to `main`). **Shared Repos:** Pull target `release/*`. | `git reset`, `git checkout`, `git revert`	                                                                                                     | **Tool 3:** Pull `tool-3/main` frequently. **Shared Repos:** Pull latest target `release/*` before starting work. |
| **Dev 1 / Dev 2**| Integration testing, Cross-feature validation               | **CI/CD:**<br/> - **Shared Repos:** Auto-deploy on merge to `release/*`.<br/> - **Tool 3:** Auto-deploy `tool-3/main` OR specific `tool-3/release/*` branches *(Needs decision)* | Automated Integration Tests, Exploratory Testing, Basic E2E. **Focus:** Test Tool 3 changes integrated with components deployed from `release/*` branches. | **Tool 3:** Ensure `tool-3/main` builds/deploys cleanly. Integrate Tool 3 features into `tool-3/release/*` via PRs for broader testing. Monitor logs.                               | **Shared Repos:** Re-deploy previous `release/*` build. **Tool 3:** Re-deploy previous `main` build OR revert commit & redeploy `main`.               | N/A (Deploys from `release/*` branches for shared repos, `main` or `release/*` for Tool 3)                         |
| **QC**           | Formal QA Testing, Sprint Sign-off (DoD)                    | **CI/CD:** Auto-deploy on merge to the target `release/*` branch (for ALL repos, including Tool 3). **`tool-3/main` is NOT deployed here.**                                     | Formal QA, Regression, Security (basic), Performance (basic). **Focus:** Test features across all integrated components originating from `release/*` branches. | Test against acceptance criteria, Log bugs, QA Sign-off on Issues meets DoD. **Crucial:** Tool 3 features tested here come *only* via the `tool-3/release/*` branch integration. | Re-deploy previous successful build from the relevant `release/*` branch (across all repos), Revert problematic merge from `release/*` & redeploy | N/A (Deploys only from `release/*` branches)                                                                     |
| **Pre-Production**| UAT, Final Release Validation, Prod Dry-run               | **CI/CD:** Manual trigger or auto-deploy from approved `release/*` branch (specific commit/tag) across **all** repositories.                                                 | UAT, Full Regression, Security Pen Testing, Performance Load Testing. Validate the complete integrated release package.                                         | Mimic Prod config, Use Prod-like data, Final sign-off. Ensure Tool 3 version matches what's in the tested `release/*` branch.                                             | Re-deploy previous stable build from `release/*`, Fix forward on `release/*` branch & redeploy                                                    | N/A (Deploys only from `release/*` branches)                                                                     |
| **PROD**         | End-user operation                                          | **CI/CD:** Manual trigger deployment of a tagged commit on `main` (across **all** repositories).                                                                          | Smoke Tests (post-deploy), Ongoing Monitoring, Alerting                                                                                           | Zero-downtime deployment, Monitor closely, Comms plan. Version deployed comes *only* from `main` which received the merge from the approved `release/*.                     | **Rollback:** Deploy previous tagged version from `main`. **Hotfix:** Use `hotfix/*` process (applies to Tool 3 `main` as well).                    | N/A (Is the source of truth - receives release merges)                                                            |

```mermaid
%%{ init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel': true, 'mainBranchName': 'main'} } }%%
gitGraph
    %% --- Initial State (Across Repos) ---
    commit id: "START" type: NORMAL tag: "v1.1.0" %% Represents common baseline/last release %%

    %% --- Team C: Tool 3 Repository (TBD) ---
    branch tool-3/main
    checkout tool-3/main
    commit id: "Tool3: TBD Commit 1" type: NORMAL
    commit id: "Tool3: TBD Commit 2" type: NORMAL
    commit id: "Tool3: TBD Commit 3 (Ready for R1.2)" type: REVERSE %% Mark commit intended for release %%

    %% --- Team C: UI Repository (OneFlow) ---
    branch ui/main
    checkout ui/main
    %% Assume ui/main matches START tag v1.1.0 %%

    %% === Release 1.2 Preparation ===
    %% Branch release branches from the common baseline (or main if appropriate)
    checkout tool-3/main
    branch tool-3/release/1.2.0 %% Branch release from common base %%
    checkout ui/main
    branch ui/release/1.2.0 %% Branch release from common base %%

    %% === Team C: Tool 3 Integration for Release 1.2 ===
    checkout tool-3/main
    %% Option 1: Create integration branch from TBD main
    branch tool-3/integ-for-R1.2
    checkout tool-3/integ-for-R1.2
    commit id: "Tool3 R1.2: Integration Work" type: NORMAL
    checkout tool-3/release/1.2.0
    merge tool-3/integ-for-R1.2 id: "Tool3 R1.2: Merge TBD work via PR" type: NORMAL
    commit id: "Tool3 R1.2: Deployed to Dev/QC" type: HIGHLIGHT

    %% === Team C: UI Feature Work for Release 1.2 ===
    checkout ui/release/1.2.0
    branch ui/feature/teamC-ui-feat
    checkout ui/feature/teamC-ui-feat
    commit id: "UI Feat: Team C Dev Work" type: NORMAL
    commit id: "UI Feat: Team C Tests" type: NORMAL
    checkout ui/release/1.2.0
    merge ui/feature/teamC-ui-feat id: "UI R1.2: Merge Team C feature PR" type: NORMAL
    commit id: "UI R1.2: Deployed to Dev/QC" type: HIGHLIGHT

    %% === Release 1.2 Stabilization & Deployment ===
    checkout tool-3/release/1.2.0
    commit id: "Tool3 R1.2: Stabilize & Final QA" type: HIGHLIGHT
    commit id: "Tool3 R1.2: Deploy PreProd" type: REVERSE

    checkout ui/release/1.2.0
    commit id: "UI R1.2: Stabilize & Final QA" type: HIGHLIGHT
    commit id: "UI R1.2: Deploy PreProd" type: REVERSE

    %% === Release 1.2 Merge to Main ===
    checkout tool-3/main
    merge tool-3/release/1.2.0 id: "Tool3: Merge R1.2 to main" type: NORMAL
    commit id: "Tool3 PROD: v1.2.0" type: NORMAL tag: "tool-3-v1.2.0" %% Repo-specific tag if needed %%

    checkout ui/main
    merge ui/release/1.2.0 id: "UI: Merge R1.2 to main" type: NORMAL
    commit id: "UI PROD: v1.2.0" type: NORMAL tag: "ui-v1.2.0" %% Repo-specific tag if needed %%

    %% --- Team C: Continue TBD on Tool 3 for next cycle ---
    checkout tool-3/main
    commit id: "Tool3: TBD Commit 4" type: NORMAL
    commit id: "Tool3: TBD Commit 5" type: NORMAL
```

### Key Differences for Team C (Tool 3):

*   **Local/Dev:** Team C primarily works off `tool-3/main`. They need robust local/dev testing to ensure `main` is stable.
*   **Integration Point:** The crucial step is merging features from `tool-3/main` (or a branch off it) into the appropriate `tool-3/release/*` branch via a formal PR. This integrates Tool 3's TBD work into the standardized release flow used by everyone else.
*   **QC/Pre-Prod/Prod:** These environments ONLY deploy code that has gone through the `release/*` branch process for *all* repositories, including Tool 3. This ensures consistency and coordinated testing of release candidates. Team C's work on `tool-3/main` doesn't reach these environments directly.


## 13. Combined Strategy

The following chart is not 100% accurate and needs tweaking or is perhaps too complicated to represent as one graph.

```mermaid
%%{ init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel': true, 'mainBranchName': 'main'} } }%%
%% This chart represents the *conceptual coordination* across multiple repos. %%
%% 'main' & 'release/*' conceptually track shared repos (UI, APIM) & integration points. %%
%% Tool branches show primary repo activity. Team C's Tool 3 uses TBD. %%

gitGraph
    %% --- Tool 3 (Team C - TBD) ---
    branch Tool3/main
    checkout Tool3/main
    commit id: "T3: Start (TBD)" type: REVERSE
    commit id: "T3: feat(C1): Dev" type: REVERSE
    commit id: "T3: feat(C2): Dev (Ready for R1.2)" type: REVERSE

    %% --- Tool 1 (Team A - OneFlow) ---
    branch Tool1/main
    checkout Tool1/main
    commit id: "T1: Start (OneFlow)" type: NORMAL

    %% --- Tool 2 (Team B - OneFlow) ---
    branch Tool2/main
    checkout Tool2/main
    commit id: "T2: Start (OneFlow)" type: NORMAL

    %% --- Main Coordinated Timeline (UI/APIM/Integration) ---
    checkout main
    commit id: "v1.1.0" type: NORMAL tag: "v1.1.0" %% Baseline UI, APIM, Tools %%

    %% === Release 1.2 Lifecycle (Coordination Point) ===
    branch release/1.2.0
    checkout release/1.2.0
    commit id: "R1.2: Prep UI/APIM/etc." type: NORMAL
    commit id: "R1.2: Deployed to Dev1 Env" type: HIGHLIGHT

    %% Feature A (Team A - Tool 1 - OneFlow)
    %% Branches conceptually from Tool1, targets release/1.2.0
    branch feature/A-T1-123
    checkout feature/A-T1-123
    commit id: "feat(A-T1): Dev" type: NORMAL
    checkout release/1.2.0
    merge feature/A-T1-123 id: "R1.2: Merge PR A-T1 (Tool1)" type: NORMAL

    %% Feature B (Team B - Tool 2 & UI - OneFlow)
    %% Branches conceptually from Tool2/UI, targets release/1.2.0
    branch feature/B-T2-UI-456
    checkout feature/B-T2-UI-456
    commit id: "feat(B-T2): Dev Tool2" type: NORMAL
    commit id: "feat(B-UI): Dev UI" type: NORMAL
    checkout release/1.2.0
    merge feature/B-T2-UI-456 id: "R1.2: Merge PR B-T2-UI (Tool2, UI)" type: NORMAL
    commit id: "R1.2: A+B Deployed to Dev1/QC1" type: HIGHLIGHT

    %% Feature C (Team C - Tool 3 TBD Integration)
    %% Integration branch created from Tool3/main TBD work, targets release/1.2.0
    checkout Tool3/main
    commit id: "T3: feat(C3): More Dev" type: REVERSE %% Concurrent TBD work on Tool3/main %%
    branch feature/C-T3-integ-789
    checkout feature/C-T3-integ-789
    commit id: "feat(C-T3): Prep for Release PR" type: REVERSE %% Indicate TBD origin %%
    checkout release/1.2.0
    merge feature/C-T3-integ-789 id: "R1.2: Merge PR C-T3 (Tool3 TBD Integ.)" type: NORMAL
    commit id: "R1.2: A+B+C Deployed to Dev1/QC1" type: HIGHLIGHT

    %% === Release 1.3 Lifecycle (Concurrent) ===
    checkout main
    branch release/1.3.0
    checkout release/1.3.0
    commit id: "R1.3: Prep UI/APIM/etc." type: NORMAL
    commit id: "R1.3: Deployed to Dev2 Env" type: HIGHLIGHT

    %% Feature D (Team A - APIM - OneFlow)
    branch feature/A-APIM-101
    checkout feature/A-APIM-101
    commit id: "feat(A-APIM): Dev APIM" type: NORMAL
    checkout release/1.3.0
    merge feature/A-APIM-101 id: "R1.3: Merge PR A-APIM" type: NORMAL
    commit id: "R1.3: D Deployed to Dev2/QC2" type: HIGHLIGHT

    %% === Finalizing Release 1.2 ===
    checkout release/1.2.0
    commit id: "R1.2: Stabilize UI/Tools" type: NORMAL
    commit id: "R1.2: Deployed QC1 Final QA" type: HIGHLIGHT
    commit id: "R1.2: Deployed PreProd UAT" type: REVERSE

    checkout main
    merge release/1.2.0 id: "Merge R1.2 to main (UI, APIM, Tools)" type: NORMAL
    commit id: "PROD Deploy v1.2.0" type: NORMAL tag: "v1.2.0"

    %% === Hotfix Example (Affecting UI - OneFlow) ===
    checkout main
    branch hotfix/HF-001-UI
    checkout hotfix/HF-001-UI
    commit id: "fix(HF-UI): Critical Prod Issue" type: NORMAL
    checkout main
    merge hotfix/HF-001-UI id: "Merge HF-001 to main (UI)" type: NORMAL
    commit id: "PROD Deploy v1.2.1" type: NORMAL tag: "v1.2.1"

    %% Forward-merge Hotfix into relevant release branch (UI)
    checkout release/1.3.0
    merge hotfix/HF-001-UI id: "R1.3: Merge HF-001 (UI)" type: NORMAL
    commit id: "R1.3: D+HF Deployed Dev2/QC2" type: HIGHLIGHT

    %% Continue TBD on Tool 3 independently
    checkout Tool3/main
    commit id: "T3: feat(C4): Ongoing TBD Dev" type: REVERSE

    %% === Continue Release 1.3 ===
    checkout release/1.3.0
    %% ... more features merge ...
    commit id: "R1.3: Stabilize & Final QA" type: HIGHLIGHT
    commit id: "R1.3: Deployed PreProd UAT" type: REVERSE
    checkout main
    merge release/1.3.0 id: "Merge R1.3 to main (UI, APIM, Tools)" type: NORMAL
    commit id: "PROD Deploy v1.3.0" type: NORMAL tag: "v1.3.0"

```

### How the Coordination Chart Works

This chart visualizes how teams coordinate work across multiple repositories and concurrent releases using the defined branching strategy:

*   **Shared Baseline:** All work originates from a common production state, represented by a tag (e.g., `v1.1.0`).
*   **Parallel Release Branches:** `release/1.2.0` and `release/1.3.0` branches are created and exist simultaneously across the relevant repositories (`ui/`, `t1/`, `t2/`, `t3/`). This allows work for different future releases to progress independently.
*   **Targeted Feature Merges:** Teams merge their completed features into the *specific release branch* they are intended for.
    *   Example: A feature for release 1.2 (`A-T1-R1.2`) merges into `t1/release/1.2.0`.
    *   Example: A feature for release 1.3 (`B-UI-R1.3`) merges into `ui/release/1.3.0`.
    *   This applies whether the feature was developed using OneFlow (`feature/*` branch) or integrated from TBD (`t3/main`).
*   **TBD Integration:** Team C's Trunk-Based Development work (done on `t3/main`) is formally brought into the release process. A specific commit or set of commits from `t3/main` is identified and merged into the correct target release branch (e.g., `t3/release/1.2.0` or `t3/release/1.3.0`) via a dedicated integration step (like a PR). This ensures TBD work follows the same testing and deployment path as other features for that release.
*   **Concurrent Development:** The chart shows commits and merges happening on both `release/1.2.0` and `release/1.3.0` branches at the same time, reflecting parallel work streams.
*   **Synchronized Stabilization & Deployment:** While development merges might happen at different times, the later stages for a *single release* are coordinated across all repositories:
    *   All `release/1.2.0` branches (in `ui/`, `t1/`, `t2/`, `t3/`) enter stabilization/QA together.
    *   They are deployed to Pre-Production together for integrated UAT.
    *   They are merged to their respective `main` branches around the same time.
*   **Unified Release Tag:** A single tag (e.g., `tag:"v1.2.0"`) applied after the coordinated merges to `main` marks the definitive state of the entire product for that production release, encompassing all team contributions across all repositories.

**Core Principle:** Individual team workflows, regardless of internal branching strategy (OneFlow vs. TBD), consistently feed into shared, **release-specific branches** (`release/*`). These release branches act as the integration and coordination points, ensuring that all necessary code is tested, stabilized, and deployed together as a cohesive product release.

## 14. Summary

This strategy provides the flexibility for teams to use their preferred branching models while maintaining organizational consistency through naming, testing, and delivery governance. It ensures agile best practices, full testability per sprint, and supports overlapping and parallel release cycles. Notification and coordination processes ensure that all teams are aware of code readiness, and that quality assurance happens at the correct stage. Team C’s use of Trunk-Based Development is preserved, with safeguards to prevent integration issues and maintain alignment with overall product delivery.
