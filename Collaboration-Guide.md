# Collaboration Guide for Teams A, B, and C

## Overview

This guide outlines how Teams A, B, and C can collaborate effectively while working on different releases of the platform. It provides a process for parallel development, testing, and deployment while addressing challenges such as:
- Different development strategies.
- Shared repositories (UI and Services) with versioning requirements.
- Concurrent releases and environment usage.

---

## Environment Usage Plan

### Updated SDLC Progression Table

| Env         | Purpose                                  | Deployment Method         | Test Focus                   | Rollback           | Update from Main      | Notes                                     |
|-------------|------------------------------------------|---------------------------|------------------------------|--------------------|-----------------------|-------------------------------------------|
| Local       | Individual dev, rapid feedback           | Local build/run           | Unit, local integration      | Local git reset    | Frequently, always before push | Teams work on feature/release branches.   |
| Dev 1       | Shared integration for Release 1.x       | CI/CD auto-deploy         | Integration, smoke           | Revert PR/branch   | Before merge to release        | Used for Release 1.x integration. UI/Services use `release/1.x` branches. |
| Dev 2       | Shared integration for Release 2.x       | CI/CD auto-deploy         | Integration, smoke           | Revert PR/branch   | Before merge to release        | Used for Release 2.x and Release 2.2 integration. UI/Services use `release/2.x` branches. |
| QC1         | Definition of Done, story sign-off       | CI/CD auto-deploy         | Manual, E2E, regression      | Revert PR/branch   | Before merge to release        | Reserved for Release 1.x testing. UI/Services use `release/1.x` branches. |
| QC2         | Definition of Done, story sign-off       | CI/CD auto-deploy         | Manual, E2E, regression      | Revert PR/branch   | Before merge to release        | Shared for Release 2.x and Release 2.2 testing. UI/Services use `release/2.x` branches. |
| Pre-Prod    | Final UAT, release validation            | CI/CD auto-deploy         | UAT, performance, sec tests  | Rollback release   | Only release branches          | Shared across all teams.                  |
| PROD        | End user access, production              | CI/CD auto-deploy         | Smoke, canary, monitoring    | Hotfix/rollback    | Only from release branch       | Shared across all teams.                  |

---

## Branching Strategy for UI and Services

### Versioning Strategy
- Each release of the platform will have its own branch for the **UI** and **Services** repositories:
  - Example: `release/1.1-ui`, `release/1.2-ui`, `release/1.1-services`, `release/1.2-services`.
- Future releases must **inherit changes** from the current stable release branch:
  - Example: `release/1.2-ui` must incorporate changes from `release/1.1-ui` before additional `1.2` changes are added.

```mermaid
graph TD
    subgraph Repositories
        UI["UI Repository"]
        Services["Services Repository"]
    end

    subgraph Branches
        release1.1_UI["release/1.1-ui"]
        release1.2_UI["release/1.2-ui"]
        release2.0_UI["release/2.0-ui"]
        release2.2_UI["release/2.2-ui"]

        release1.1_Services["release/1.1-services"]
        release1.2_Services["release/1.2-services"]
        release2.0_Services["release/2.0-services"]
        release2.2_Services["release/2.2-services"]
    end

    UI --> release1.1_UI
    UI --> release1.2_UI
    UI --> release2.0_UI
    UI --> release2.2_UI

    Services --> release1.1_Services
    Services --> release1.2_Services
    Services --> release2.0_Services
    Services --> release2.2_Services

    release1.1_UI --> release1.2_UI
    release1.2_UI --> release2.0_UI
    release2.0_UI --> release2.2_UI

    release1.1_Services --> release1.2_Services
    release1.2_Services --> release2.0_Services
    release2.0_Services --> release2.2_Services
```

### Feature Branches
- Teams will create feature branches off the release branches for their user stories (e.g., `feature/story-123-ui` for UI changes or `feature/story-123-services` for Services changes).

```mermaid
graph TD
    subgraph ReleaseBranches
        main["main"]
        release1.1["release/1.1"]
        release1.2["release/1.2"]
        release2.0["release/2.0"]
        release2.2["release/2.2"]
    end

    subgraph FeatureBranches
        feature1.1["feature/story-123 (1.1)"]
        feature1.2["feature/story-456 (1.2)"]
        feature2.0["feature/story-789 (2.0)"]
        feature2.2["feature/story-987 (2.2)"]
    end

    main --> release1.1
    release1.1 --> feature1.1
    feature1.1 --> release1.1

    release1.1 --> release1.2
    release1.2 --> feature1.2
    feature1.2 --> release1.2

    release1.2 --> release2.0
    release2.0 --> feature2.0
    feature2.0 --> release2.0

    release2.0 --> release2.2
    release2.2 --> feature2.2
    feature2.2 --> release2.2
```

### Merge Process
1. **Scheduled Updates:** Changes from current releases (e.g., `release/1.1`) will be merged into future release branches (e.g., `release/1.2`) weekly or as needed.
2. **Conflict Resolution:** Any conflicts during merging will be resolved by the team responsible for the future release.

```mermaid
graph TD
    subgraph Current Release
        release1.1["release/1.1"]
    end

    subgraph Future Releases
        release1.2["release/1.2"]
        release2.0["release/2.0"]
        release2.2["release/2.2"]
    end

    subgraph Local Development
        feature1.1["Feature Branch (feature/story-123)"]
        feature1.2["Feature Branch (feature/story-456)"]
        feature2.0["Feature Branch (feature/story-789)"]
        feature2.2["Feature Branch (feature/story-987)"]
    end

    feature1.1 --> release1.1
    release1.1 --> release1.2
    release1.2 --> feature1.2
    feature1.2 --> release1.2

    release1.2 --> release2.0
    release2.0 --> feature2.0
    feature2.0 --> release2.0

    release2.0 --> release2.2
    release2.2 --> feature2.2
    feature2.2 --> release2.2
```

---

## Release Coordination

```mermaid
graph TD
    subgraph Development
        Dev1["Dev 1 (Release 1.1, Release 1.2)"]
        Dev2["Dev 2 (Release 2.0, Release 2.2)"]
    end

    subgraph Testing
        QC1["QC1 (Release 1.1, Release 1.2)"]
        QC2["QC2 (Release 2.0, Release 2.2)"]
    end

    subgraph Validation
        PreProd["Pre-Prod (All Releases)"]
    end

    subgraph Production
        PROD["PROD (All Releases)"]
    end

    Dev1 --> QC1
    Dev2 --> QC2
    QC1 --> PreProd
    QC2 --> PreProd
    PreProd --> PROD
```

### Release Ownership of Environments
| Environment | Assigned Releases | Purpose                                   | Notes                                     |
|-------------|-------------------|-------------------------------------------|-------------------------------------------|
| Dev 1       | Release 1.1, 1.2  | Integration testing for Release 1.x       | Shared across Teams B and C.              |
| Dev 2       | Release 2.0, 2.2  | Integration testing for Release 2.x       | Shared across Teams A and C.              |
| QC1         | Release 1.1, 1.2  | Testing and sign-off for Release 1.x      | Reserved for Functional Area 3 testing.   |
| QC2         | Release 2.0, 2.2  | Testing and sign-off for Release 2.x      | Shared for Functional Areas 2 and 3.      |

### Procedure for Updating Future Releases with Changes from Current Releases
1. **When to Pull:** 
   - After a release branch reaches stability in QC (e.g., `release/1.1` passes testing in QC1).
   - Before merging feature branches for future releases into their release branches.

2. **How to Pull:** 
   - Use a CI/CD pipeline to automate merging changes from earlier releases into future release branches.
   - Run automated tests in Dev 1 or Dev 2 to validate changes before merging.

---

## Deployment Rules and Safeguards for UI and Services

1. **Environment-Specific Deployment Rules:**
   - Ensure that only the correct version of UI and Services is deployed to each environment:
     - Dev 1/QC1: Deploy branches for Release 1.x (e.g., `release/1.1-ui`, `release/1.2-ui`).
     - Dev 2/QC2: Deploy branches for Release 2.x (e.g., `release/2.0-ui`, `release/2.2-ui`).

2. **Approval Process:**
   - Require approval from all impacted teams for changes to shared repositories (UI and Services).

3. **Automated Smoke Tests:** 
   - Run smoke tests immediately after deployments to ensure the correct versions are deployed.

---

## Environment Workflow Diagram

```mermaid
graph TD
    subgraph Development
        Local["Local Dev"]
        Dev1["Dev 1 (Release 1.x)"]
        Dev2["Dev 2 (Release 2.x, Release 2.2)"]
    end
    
    subgraph Testing
        QC1["QC1 (Release 1.x)"]
        QC2["QC2 (Release 2.x, Release 2.2)"]
    end
    
    subgraph Release Validation
        PreProd["Pre-Prod"]
    end
    
    subgraph Production
        Prod["PROD"]
    end
    
    Local --> Dev1
    Local --> Dev2
    Dev1 --> QC1
    Dev2 --> QC2
    QC1 --> PreProd
    QC2 --> PreProd
    PreProd --> Prod
```

---

## Recommendations for Improvement

1. Automate the process for merging earlier release updates into future release branches using CI/CD pipelines.
   - **Trigger:** When a release branch is updated (e.g., `release/1.1` receives a change).
   - **Validation:** Automatically run tests in Dev 1 or Dev 2 to ensure integration before merging.

2. Increase communication using GitHub Projects and labels to track backlog items by team and release.

3. Enforce stricter rules for production deployments:
   - Require testing and sign-off in Pre-Prod before deploying to production.
   - Use automated smoke tests to ensure stability immediately after deployment.


# Recommendation for Shared Environment Usage Across Multiple Releases

When multiple releases (e.g., Release 1.1 and Release 1.2 or Release 2.1 and Release 2.2) need to share a single environment (e.g., QC1 or QC2), the following generic strategy should be used to ensure effective testing and avoid conflicts, while also allowing flexibility for emergencies:

---

## 1. Environment Assignment
- Assign the shared environment to all relevant releases but establish a **clear schedule** to alternate its usage.
- Example scheduling strategies:
  - **Time-Based Slots:** Allocate specific time slots (e.g., mornings for Release 1.1, afternoons for Release 1.2).
  - **Day-Based Scheduling:** Assign even-numbered days for one release (e.g., Release 1.1) and odd-numbered days for another (e.g., Release 1.2).
- Ensure this schedule is documented and shared with all teams involved.

---

## 2. Branching and Deployment
- Each release must have its own dedicated branches in the shared repositories:
  - For example:
    - `release/1.1-ui` and `release/1.2-ui` for the UI repository.
    - `release/1.1-services` and `release/1.2-services` for the Services repository.
- When deploying to the shared environment:
  - Deploy the **specific release branches** corresponding to the release being tested.
  - Ensure that changes from earlier releases are merged into future release branches as needed.

---

## 3. Communication and Coordination
- Use a shared tracker (e.g., GitHub Projects or a scheduling tool) to:
  - Document which release is currently deployed in the environment.
  - Clearly indicate when the environment will switch to the next release.
- Communicate the schedule and current state of the environment with all relevant teams to avoid conflicts.

---

## 4. Automation for Environment Switching
- Automate the process of deploying the correct release branches to the shared environment:
  - Use CI/CD pipelines to deploy and validate the appropriate branches during the assigned time slot.
  - Include automated checks to verify that the correct branches are deployed before testing begins.
- Automating this process reduces manual errors and ensures consistency in deployments.

---

## 5. Testing Best Practices
- Ensure that:
  - All test cases for one release are executed and signed off **before switching** to another release.
  - Each release's test results are documented and stored separately to avoid confusion.
- If critical fixes are required for a release, they should be merged into the respective branches and redeployed to the shared environment for re-testing.

---

## 6. Environment Reset
- After testing is complete for one release, **reset the shared environment** before deploying the next release.
- This ensures a clean slate for testing and avoids conflicts between releases.

---

## 7. Manual Override for Emergency Testing
- In case of **emergency testing needs**, allow for **manual overrides** to adjust the schedule:
  - Notify all relevant teams immediately about the change.
  - Update the shared tracker to reflect the new testing schedule and environment state.
  - Once the emergency testing is complete, reset the environment and return to the original schedule.

---

## 8. Alternative Option: Temporary Use of Another Environment
If alternating between releases in a shared environment is not feasible due to time constraints, consider temporarily repurposing another environment:
- Use one shared environment (e.g., QC1) for one release and temporarily repurpose another environment (e.g., QC2 or Pre-Prod) for the other release.
- Ensure the repurposed environment is reset and returned to its intended purpose after testing is complete.

---

### Summary
Following these steps ensures that multiple releases can share a single environment effectively without conflicts, while providing flexibility for emergency testing or other unforeseen needs.