# Product Delivery Strategy

**Goal:** To establish a consistent, efficient, and agile-friendly delivery process that supports concurrent release development, enables thorough testing within sprints, and accommodates varying team preferences while maintaining overall coherence across the product ecosystem.

**Guiding Principles:**

1.  **Agile Alignment:** Support the ability for teams to deliver potentially shippable increments within each sprint, meeting the Definition of Done (DoD) through testing in the QC environment.
2.  **Concurrent Releases:** Enable parallel development and testing of features slated for different future releases.
3.  **Consistency:** Maintain uniform practices for branch naming, commit messages, release identification (milestones), and PR processes across all teams and repositories.
4.  **Clarity & Traceability:** Ensure clear lineage from requirements (issues) to code (branches, commits) to deployments.
5.  **Quality:** Integrate testing throughout the lifecycle, from local development to production.
6.  **Controlled Autonomy:** Allow teams flexibility in their *internal* feature branching within their primary repositories where feasible, but enforce a unified strategy for integration, releases, and shared repositories.
7.  **No Feature Flags (Current State):** The strategy must operate effectively without relying on feature flags. Future introduction of feature flags could simplify aspects of this strategy.

---

## 1. Repository & Backlog Management

*   **Product Backlog:** Continue using the single GitHub repository and project board for all issues (User Stories, Bugs, Tasks, etc.).
*   **Issue Tracking:** All work must be tracked via GitHub Issues. Each issue should be assigned to the relevant team(s) and linked to a **Milestone** representing the target release.
*   **Repositories:** Maintain separation by functional area (UI, Services, Tool 1, Tool 2, Tool 3, APIM). Teams work across repositories as needed.

---

## 2. Branching Strategy

A hybrid approach is recommended to balance consistency with team preferences. A core Gitflow-inspired model will be used for release management and shared repositories, with allowances for TBD within specific team repositories.

**Core Branches (All Repositories):**

1.  **`main`:**
    *   Represents the latest production-ready code.
    *   **NEVER** commit directly to `main`.
    *   Merges into `main` **only** come from approved `release/*` or `hotfix/*` branches.
    *   Deployments to **PROD** are triggered by tags created on `main`.
2.  **`release/{major}.{minor}.{patch}` (e.g., `release/1.2.0`, `release/1.3.0`):**
    *   Created from `main` when preparing for a new release.
    *   Used to stabilize a specific release, incorporating features targeted for that release.
    *   Bug fixes specific to the release are merged here.
    *   Deployed to **QC** and **Pre-Production**.
    *   Once stable and approved, merged into `main` (and tagged), and potentially back-merged into other active `release/*` branches if necessary (e.g., critical fixes).
    *   **Handling Concurrent Releases:** Multiple `release/*` branches can exist concurrently (e.g., `release/1.2.0` for the next release, `release/1.3.0` for the one after). Features are merged into the *specific* `release/*` branch they target.
3.  **`feature/{issue-key}-{short-description}` (e.g., `feature/PROJ-123-add-user-login`, `feature/PROJ-456-update-reporting`):**
    *   Created from the *target* `release/*` branch (or `main` if starting work far ahead of a specific release branch creation, but prefer targeting a release branch).
    *   Used for developing new features or non-urgent bug fixes.
    *   Scope can be a single story or a logical group of related stories.
    *   Merged back into the *target* `release/*` branch via Pull Request (PR).
4.  **`hotfix/{issue-key}-{short-description}` (e.g., `hotfix/PROJ-789-critical-login-bug`):**
    *   Created directly from `main`.
    *   Used *only* for urgent fixes needed in **PROD**.
    *   Minimal changes allowed.
    *   Once tested and approved, merged into `main` (and tagged for deployment) and also merged into active `release/*` branches.

**Branch Naming Conventions:**

*   Use lowercase letters, numbers, and hyphens (`-`).
*   Prefixes are mandatory: `feature/`, `release/`, `hotfix/`.
*   Include the relevant Issue Key (from the central backlog repo) for traceability.
*   Example: `feature/PROJ-123-user-profile-update`

**Commit Message Conventions:**

*   Adopt [Conventional Commits](https://www.conventionalcommits.org/). This standardizes messages and facilitates automated changelog generation.
*   Format: `<type>[optional scope]: <description>` (e.g., `feat(ui): add login button`, `fix(tool1): resolve calculation error PROJ-456`)
*   Enforce via commit hooks or PR checks if possible.

**Release Naming:**

*   Use GitHub **Milestones** for tracking releases.
*   Name milestones consistently, ideally using Semantic Versioning (e.g., `v1.2.0`, `v1.3.0`).

**Team-Specific Variations:**

*   **Teams A & B (Modified OneFlow):**
    *   Follow the core strategy above for all repositories they interact with (Tool 1/2, UI, APIM, Services).
    *   Their `feature/*` branches originate from and merge back into the appropriate `release/*` branch via PRs.
*   **Team C (Trunk-Based Development for Tool 3):**
    *   **For the `tool-3` repository ONLY:**
        *   Team C can commit frequently to `tool-3/main` (potentially via short-lived task branches merged quickly without formal PRs *if desired internally*, though PRs to main are still recommended for visibility).
        *   **Crucially:** `tool-3/main` **is NOT directly deployed** beyond the Dev environments. It represents the latest *development* state of Tool 3.
        *   **Integration:** When features from Tool 3 are needed for a specific release (e.g., `release/1.2.0`), a branch will be created from the *relevant commit* on `tool-3/main` and merged into the corresponding `release/1.2.0` branch in the `tool-3` repo via a standard PR. Alternatively, the `release/1.2.0` branch itself can be created from an appropriate point on `tool-3/main`. This integrates Tool 3's TBD work into the standardized release process.
    *   **For UI, APIM, Services:** Team C **must** follow the core branching strategy (feature branches targeting `release/*` branches) when working in these shared repositories. TBD is not suitable here without feature flags due to coordination needs.
*   **Support Team:** Follows the core strategy when making code changes. Primarily involved in pipeline setup, monitoring, and infrastructure-as-code within repositories (often targeting `main` or `release/*` branches depending on the change).

**Branching Flow Diagram (Simplified Core Model):**

```mermaid
graph LR
    %% Define Nodes with unique IDs for clarity
    main_start(main);
    main_after_release_merge(main);
    main_after_hotfix_merge(main);

    %% Release 1.2 Branching and Feature Work
    subgraph Release 1.2 Cycle
        direction LR
        %% Branch 'release/1.2.0' from 'main'
        main_start -- Branch --> r1_2_start(release/1.2.0);

        %% Feature A development
        r1_2_start -- Branch --> feat_A(feature/A);
        feat_A -- Work --> feat_A_done(feature/A);
        feat_A_done -- PR --> r1_2_A_merged(release/1.2.0);

        %% Feature B development
        r1_2_start -- Branch --> feat_B(feature/B);
        feat_B -- Work --> feat_B_done(feature/B);
        feat_B_done -- PR --> r1_2_B_merged(release/1.2.0);

        %% Stabilization phase (conceptual node)
        r1_2_A_merged --> r1_2_stabilized(release/1.2.0 Stabilized);
        r1_2_B_merged --> r1_2_stabilized;
    end

    %% Release 1.3 Branching and Feature Work (Concurrent)
    subgraph Release 1.3 Cycle
        direction LR
        %% Branch 'release/1.3.0' from 'main' (can happen anytime after main_start)
        main_start -- Branch --> r1_3_start(release/1.3.0);

        %% Feature D development
        r1_3_start -- Branch --> feat_D(feature/D);
        feat_D -- Work --> feat_D_done(feature/D);
        feat_D_done -- PR --> r1_3_D_merged(release/1.3.0);
        %% Release 1.3 continues its lifecycle...
    end
```

---

## 3. Environment Strategy

This table outlines the purpose and processes for each environment.

| Environment      | Activity                                        | Deployment Strategy                                                                 | Test Strategy                                                                                                | Best Practices                                                                                              | Rollback Strategy                                                                 | Updating from `main`/`release`                          |
| :--------------- | :---------------------------------------------- | :---------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- | :------------------------------------------------------ |
| **Local Sandbox**| Initial development, unit testing, debugging    | Build & run locally (Docker Compose, local services)                                | Unit Tests, Local Integration Tests (mocks/stubs), Developer self-testing                                  | Commit often, Conventional Commits, Write tests alongside code, Keep features small, Pull frequently          | `git reset`, `git checkout`, `git revert`                                           | Pull latest `main` or target `release/*` before starting work |
| **Dev 1 / Dev 2**| Integration testing, Cross-feature validation | **CI/CD:** Auto-deploy on merge to specific `release/*` branches.                     | Automated Integration Tests, Exploratory Testing by Devs/QA, Basic E2E flows, Contract Testing (Services)  | Deploy early & often, Monitor deployment logs, Address integration issues quickly, Use shared test data | Re-deploy previous successful build, Revert merge commit & redeploy             | N/A (Deploys *from* release branches)                   |
|                  | *Concurrent Release Support:*                   | **Option A (If 2 Dev envs):** Dev1 <- `release/current`, Dev2 <- `release/next`   | Test features specific to the deployed release branch.                                                       | Keep environments aligned with their target release branch state.                                           |                                                                                   |                                                         |
|                  |                                                 | **Option B (If 1 Dev env):** Dev <- `release/current` (or rotates)                |                                                                                                              | Clear communication on which release is currently deployed.                                                 |                                                                                   |                                                         |
| **QC**           | Formal QA Testing, Sprint Sign-off (DoD)        | **CI/CD:** Auto-deploy on merge to the primary `release/*` branch intended for QA. | Formal QA (Manual/Automated E2E Test Suites), Regression Testing, Security Scans (basic), Performance (basic) | Test against acceptance criteria, Log bugs clearly in Backlog, QA Sign-off on Issues, Stable test data       | Re-deploy previous successful build, Revert problematic merge & redeploy          | N/A (Deploys *from* release branches)                   |
|                  | *Concurrent Release Support:*                   | **Option A (If 2 QC envs):** QC1 <- `release/current`, QC2 <- `release/next`      | Dedicated testing per release branch.                                                                        | Ensures features for future releases meet DoD within the sprint.                                            |                                                                                   |                                                         |
|                  |                                                 | **Option B (If 1 QC env):** QC <- `release/current`. Test `release/next` in Dev2. | Testing of future releases might be less formal if done in Dev.                                              | Prioritize testing the imminent release.                                                                    |                                                                                   |                                                         |
| **Pre-Production**| UAT, Final Release Validation, Prod Dry-run   | **CI/CD:** Manual trigger or auto-deploy from *approved* `release/*` branch (tagged). | User Acceptance Testing (UAT), Full Regression Suite, Security Penetration Testing, Performance Load Testing | Mimic Prod config closely, Use anonymized Prod-like data, Final stakeholder sign-off, Deploy Prod version | Re-deploy previous stable build, Fix forward on `release/*` branch & redeploy | N/A (Deploys *from* release branches)                   |
| **PROD**         | End-user operation                              | **CI/CD:** Manual trigger deployment of a *tagged commit* on `main`.              | Smoke Tests (post-deploy), Ongoing Monitoring, Alerting                                                      | Zero-downtime deployment (Blue/Green, Canary if possible), Monitor closely post-deploy, Comms plan        | **Rollback:** Deploy previous tagged version. **Hotfix:** Use `hotfix/*` process. | N/A (Is the source of truth - receives release merges) |

---

## 4. Deployment Strategy

*   **Automation:** Utilize CI/CD pipelines (e.g., GitHub Actions) for building, testing, and deploying code.
*   **Triggers:**
    *   **Dev/QC:** Automatic deployment upon successful merge to designated `release/*` branches.
    *   **Pre-Prod:** Triggered deployment (manual or auto after approvals) from the specific commit/tag on the `release/*` branch intended for the release.
    *   **PROD:** Manually triggered deployment from a specific *tag* on the `main` branch.
*   **Infrastructure as Code (IaC):** Manage environment configurations using IaC principles (Terraform, ARM Templates, etc.), stored in relevant repositories (potentially a dedicated Ops repo or within service repos).
*   **Secrets Management:** Use secure secret stores (e.g., Azure Key Vault, HashiCorp Vault, GitHub Secrets) appropriate for each environment.

---

## 5. Testing Strategy

*   **Unit Tests:** Written by developers alongside code. Run automatically on local builds and in CI pipelines for feature branches.
*   **Integration Tests:** Test interactions between components/services. Run automatically in CI pipelines after builds, primarily targeting deployments to Dev environments.
*   **End-to-End (E