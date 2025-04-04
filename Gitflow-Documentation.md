![image](https://github.com/user-attachments/assets/cdd08ea9-f4f1-41ed-83f4-2778b4868b9a)

This document outlines the Gitflow process used for managing branches and releases in Auro repos. The diagram above provides a visual representation of the workflow.

## Branch Types and Their Purpose

1. **`main` (Stable Releases)**  
   - The `main` branch contains production-ready code.  
   - Only stable releases are merged into this branch.  
   - Version tags (e.g., `v1.0.0`,`v1.3.0`) are created here.

2. **`dev` (Working Branch)**  
   - The `dev` branch is the default branch for ongoing development.  
   - All feature branches are merged into `dev` before being prepared for release.

3. **`feature/x/x` (Feature Branches)**  
   - Feature branches are created from `dev` for new features or enhancements.  
   - Naming convention: `feature/{broad}/{narrow}`.  
   - Once completed, they are merged back into `dev`.

4. **`hotfix/x/x` (Hotfix Branches)**  
   - Hotfix branches are created from `main` to address critical issues in production.  
   - Naming convention: `hotfix/{issue}/{detail}`.  
   - After completion, they are merged into both `main` and `dev`.

5. **`rc/{issue}` (Release Candidate Branches)**  
   - Release candidate branches are created from `dev` when the code is locked and ready for release.  
   - Naming convention: `rc/{issue}`.  
   - These branches are used for final testing and preparation before merging into `main`.
   - RC version tags (e.g., `v1.0.0-rc.1`,`v1.0.0-rc.2`) are created here.

## Workflow Steps

1. **Feature Development**  
   - Create a `feature/x/x` branch from `dev`.  
   - Develop the feature and open a pull request (PR) to merge it back into `dev`.  
   - Once approved, merge the feature branch into `dev`.

2. **Hotfix Process**  
   - Create a `hotfix/x/x` branch from `main`.  
   - Fix the issue and open a PR to merge it into both `main` and `dev`.  
   - Once approved, merge the hotfix branch into `main` and `dev`.
   - Version number references and changelog need to be cleared before merging changes into `dev`.

3. **Release Candidate Creation**  
   - When the `dev` branch is ready for release, create an `rc/{issue}` branch based off of `dev`.  
   - Perform final testing with pre-release version.  
   - Once the release candidate is approved, merge it into `main`.

4. **Stable Release**  
   - After merging the release candidate into `main`, semantic-release will create a version tag (e.g., `v2.1.0`).  

## Merge and Rebase Guidelines

- **Merge**:  
  - Use merge commits to combine branches (e.g., merging `hotfix/x/x` into `main` and `dev`).
- **Rebase**:  
  - Use rebasing to keep feature branches up-to-date with `dev`.

## Conventional Commits

To ensure compatibility with `semantic-release`, all commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification. This allows for automated versioning and changelog generation. Below are the key types of commit messages and their impact on versioning:

- **feat**: A new feature.  
  - **Version Impact**: Increments the **minor** version (e.g., `1.2.0` → `1.3.0`).
  - Example: `feat: add user authentication`.

- **fix**: A bug fix.  
  - **Version Impact**: Increments the **patch** version (e.g., `1.2.0` → `1.2.1`).
  - Example: `fix: resolve login issue`.

- **perf**: A code change that improves performance.  
  - **Version Impact**: Increments the **patch** version (e.g., `1.2.0` → `1.2.1`).
  - Example: `perf: optimize database queries`.

- **docs**: Documentation changes.  
  - **Version Impact**: Does not affect the version.  
  - Example: `docs: update README with setup instructions`.

- **style**: Code style changes (e.g., formatting, missing semicolons).  
  - **Version Impact**: Does not affect the version.  
  - Example: `style: format code with Prettier`.

- **refactor**: Code refactoring without changing functionality.  
  - **Version Impact**: Does not affect the version.  
  - Example: `refactor: optimize API calls`.

- **test**: Adding or updating tests.  
  - **Version Impact**: Does not affect the version.  
  - Example: `test: add unit tests for login`.

- **chore**: Maintenance tasks (e.g., updating dependencies).  
  - **Version Impact**: Does not affect the version.  
  - Example: `chore: update semantic-release configuration`.

### Breaking Changes

If a commit introduces a breaking change, include `BREAKING CHANGE:` in the commit body.  

- **Version Impact**: Increments the **major** version (e.g., `1.2.0` → `2.0.0`).  
- Example:

  ```text
  feat: update API to v2

  BREAKING CHANGE: The API endpoint `/v1/users` has been replaced with `/v2/users`.
  ```

By adhering to this standard, the team ensures consistent commit messages and enables `semantic-release` to manage versioning effectively.

## Additional Notes

- **Breaking Changes**:  
  - A bot will analyze every PR for breaking changes and add a label. This will force the PR to require approval from release managers.
- **PRs trigger releases**:  
  - Open PRs for any branch: `@aurodesignsystem-dev/auro-formkit:{date}.{pr#}.{iteration#}`.  
  - Open RC PRs into main: `@aurodesignsystem/auro-formkit:{version}-rc.{iteration#}`.

By following this Gitflow process, the team ensures a structured and efficient workflow for managing development, testing, and releases.
