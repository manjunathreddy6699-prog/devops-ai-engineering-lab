# GitHub Actions --- Practical Learning & Review Guide

**Purpose:** A long-term reference for the GitHub Actions concepts
covered in the `devops-ai-engineering-lab` learning journey. The
practice YAML files remain in `.github/workflows/`; this document
explains what each concept means, when to use it, how it works, and
gives representative examples.

**Project context:** Azure DevOps/DevOps engineer preparing to use
GitHub Actions for Azure Data Factory (ADF) ARM template deployments,
Azure Synapse deployments, Azure Web Apps, and existing SonarQube,
Dependabot, and Apiiro integrations.

> Examples are learning patterns, not drop-in production configurations.
> Replace placeholders, verify current action versions and full commit
> SHAs, and confirm project-specific settings before production use.

## Contents

1.  Fundamentals and workflow anatomy
2.  Triggers, branches, paths, and manual runs
3.  Jobs, dependencies, parallel execution
4.  Conditions, expressions, and status functions
5.  Variables, contexts, and secrets
6.  Outputs, artifacts, and caching
7.  Matrix strategies
8.  Reusable workflows
9.  Environments and approvals
10. Branch protection, CODEOWNERS, and rulesets
11. GITHUB_TOKEN and permissions
12. Azure authentication with OIDC
13. Concurrency
14. Runners
15. Git collaboration workflow
16. Git recovery, revert, and cherry-pick
17. Deployment and rollback strategies
18. Workflow and supply-chain security
19. Pull-request security
20. SonarQube, Dependabot, and Apiiro
21. Applying the concepts to the Azure project
22. Troubleshooting
23. Command and expression reference
24. Practice workflow inventory
25. Production readiness checklist

------------------------------------------------------------------------

# 1. Fundamentals and workflow anatomy

GitHub Actions is GitHub's automation and CI/CD platform. It runs
workflows in response to repository events or manual/scheduled triggers.
Workflow definitions are YAML files stored in `.github/workflows/`.

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  Workflow                            The complete automation defined in
                                      a YAML file.

  Event/trigger                       An event that starts a workflow,
                                      such as `push`, `pull_request`, or
                                      `workflow_dispatch`.

  Job                                 A group of steps that runs on a
                                      runner.

  Step                                An individual action or shell
                                      command in a job.

  Action                              A reusable automation unit
                                      referenced with `uses:`.

  Runner                              The machine/compute environment
                                      executing a job.

  Artifact                            A file/package produced by a
                                      workflow and made available to
                                      later jobs or downloads.

  Cache                               Stored data used to speed up later
                                      workflow runs, commonly
                                      dependencies.

  Environment                         A deployment target/configuration
                                      boundary such as DEV, UAT, or PROD.

  Context                             Runtime data exposed through
                                      expressions such as `github`,
                                      `vars`, `secrets`, `needs`, and
                                      `matrix`.
  -----------------------------------------------------------------------

Basic workflow:

``` yaml
name: CI

on:
  push:
    branches: [dev]
  pull_request:
    branches: [dev]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run build
        run: echo "Build and test here"
```

Execution model: 1. GitHub receives an event. 2. The event is checked
against workflow filters. 3. GitHub schedules each eligible job on a
matching runner. 4. Steps in a job execute in order. 5. Job results and
dependencies determine which jobs proceed.

Each job normally runs on its own runner. Files in one job do not
automatically appear in another job; use artifacts or an external
storage service to transfer files.

# 2. Triggers, branches, paths, and manual runs

## Common triggers

-   `push`: run when commits are pushed. Often used for CI after commits
    land or deployment after a PR is merged.
-   `pull_request`: run validation for PR activity. Commonly used for
    build, tests, linting, and security scans before merge.
-   `workflow_dispatch`: allow an authorized user to start a workflow
    manually.

``` yaml
on:
  push:
    branches: [dev, uat, main]
  pull_request:
    branches: [dev]
  workflow_dispatch:
```

Manual inputs can make a workflow configurable:

``` yaml
on:
  workflow_dispatch:
    inputs:
      target:
        description: Deployment target
        required: true
        type: choice
        options: [DEV, UAT]
```

Validate manual inputs and apply environment protections; an input is
not an authorization control.

## Branch filters

``` yaml
on:
  push:
    branches:
      - dev
      - uat
      - main
```

Use branch filters when a workflow should run only for selected
branches, such as deployment branches.

## Path filters

``` yaml
on:
  push:
    branches: [dev]
    paths:
      - '.github/workflows/**'
      - 'src/**'
      - 'infra/**'
```

Use path filters to avoid running workflows for unrelated file changes.
Think carefully about required checks: a workflow skipped by a filter
may not produce the check result you expect for branch protection.

When both branch and path filters are configured, the event must satisfy
both sets of criteria.

# 3. Jobs, dependencies, and parallel execution

## Sequential jobs with `needs`

``` yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Test"

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy"
```

`needs` creates a dependency. Here, build → test → deploy. A dependent
job is normally skipped if a required dependency fails or is skipped,
unless its condition/status logic changes that behavior.

## Parallel jobs

Jobs without dependencies can run concurrently:

``` yaml
jobs:
  unit_tests:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Unit tests"

  security_scan:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Security scan"

  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Lint"
```

Use parallel jobs for independent work to reduce total pipeline
duration. Parallelism consumes runner capacity.

## Parallel checks followed by a gate

``` yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"

  unit_tests:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Unit tests"

  security_scan:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Security scan"

  package:
    needs: [unit_tests, security_scan]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Package after required checks"
```

Use this when independent tests/scans can run together but packaging or
deployment must wait for all required checks.

# 4. Conditions, expressions, and status functions

Conditions decide whether a job or step runs.

``` yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Production branch"
```

Useful expression functions:

-   `contains(value, search)`: checks whether a string or supported
    collection contains a value.
-   `startsWith(value, search)`: checks whether a string begins with a
    value.

``` yaml
if: startsWith(github.ref, 'refs/heads/feature/')
```

Use expressions for workflow routing and conditional execution, not as a
security boundary.

## Status functions

  -------------------------------------------------------------------------------
  Function                Meaning                         Example use
  ----------------------- ------------------------------- -----------------------
  `success()`             Required preceding work         Normal success-only
                          succeeded.                      step.

  `failure()`             A preceding step/job failed.    Failure diagnostics or
                                                          notification.

  `always()`              Run regardless of               Cleanup or report
                          success/failure/cancellation,   collection.
                          subject to workflow/runner      
                          behavior.                       

  `cancelled()`           Workflow/job was cancelled.     Cancellation-specific
                                                          handling.
  -------------------------------------------------------------------------------

``` yaml
- name: Collect diagnostics
  if: failure()
  run: echo "Collect failure details"

- name: Cleanup
  if: always()
  run: echo "Cleanup"
```

Do not use `always()` to force a deployment to proceed after a failed
prerequisite. A separate cancellation practice explored `cancelled()`
and how a cancelled run differs from a normal failure.

# 5. Variables, contexts, and secrets

## Environment variables

Variables can be defined at workflow, job, or step scope:

``` yaml
env:
  APP_NAME: sample-app

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "$APP_NAME"
```

Narrower scopes can override broader scopes.

## GitHub configuration variables (`vars`)

Non-secret configuration can be stored as repository-, organization-, or
environment-level variables.

``` yaml
- name: Print region
  env:
    DEPLOY_REGION: ${{ vars.DEPLOY_REGION }}
  run: echo "$DEPLOY_REGION"
```

Important: `${{ vars.DEPLOY_REGION }}` is a GitHub expression. It does
not automatically create a shell variable. Map it through `env:` before
using `$DEPLOY_REGION` in a shell.

## GitHub contexts

Contexts expose runtime metadata. Common expressions:

  ---------------------------------------------------------------------------------
  Expression                                    Meaning
  --------------------------------------------- -----------------------------------
  `${{ github.actor }}`                         Actor associated with the event.

  `${{ github.ref }}`                           Full branch/tag reference.

  `${{ github.ref_name }}`                      Short branch/tag name.

  `${{ github.event_name }}`                    Event that triggered the workflow.

  `${{ github.repository }}`                    Repository in `OWNER/REPO` form.

  `${{ github.event.pull_request.title }}`      PR title for applicable PR events.

  `${{ github.event.pull_request.head.ref }}`   PR source branch for applicable PR
                                                events.

  `${{ needs.build.result }}`                   Result of a dependency job.

  `${{ needs.build.outputs.version }}`          Declared job output.

  `${{ matrix.python-version }}`                Current matrix value.
  ---------------------------------------------------------------------------------

A context property is available only when the event provides it. For
example, PR-specific fields should not be assumed to exist on a `push`
event.

## Secrets

Secrets hold sensitive values such as tokens and credentials:

``` yaml
- name: Run scanner
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  run: ./run-scan.sh
```

Rules: - Never print secrets. - Expose a secret only to the step that
needs it. - Never pass deployment credentials to untrusted PR code. -
Prefer short-lived credentials such as OIDC where supported. - Use
minimum permissions and scope. - Rotate credentials if exposure is
suspected.

GitHub attempts to mask registered secret values in logs, but masking is
best-effort, not a security boundary. Encoded, transformed, partial,
derived, or otherwise altered values may not be masked. Secrets can also
leak through artifacts, debug output, URLs, command output, or external
transmission. Never echo a secret merely because masking exists.

# 6. Outputs, artifacts, and caching

## Job outputs

Use job outputs to pass small values (for example, selected environment,
version, or deployment decision) between jobs.

``` yaml
jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      target_env: ${{ steps.choose.outputs.target_env }}
    steps:
      - id: choose
        run: echo "target_env=DEV" >> "$GITHUB_OUTPUT"

  deploy:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - run: echo "Target: ${{ needs.prepare.outputs.target_env }}"
```

The step writes to `$GITHUB_OUTPUT`; the job maps the step output; a
dependent job reads it through `needs`. Do not use outputs to transfer
large files or secrets.

## Artifacts

Artifacts transfer build outputs/reports between jobs or preserve them
after a workflow run.

``` yaml
- name: Upload package
  uses: actions/upload-artifact@v4
  with:
    name: application-package
    path: dist/
```

Download in a later job:

``` yaml
- name: Download package
  uses: actions/download-artifact@v4
  with:
    name: application-package
    path: downloaded/
```

Use artifacts for packages, test reports, deployment bundles, and
diagnostics. An artifact is a workflow output; a cache is intended to
accelerate repeated work. Do not place secrets in artifacts; set
appropriate retention/access controls.

## Caching

Caching reuses dependencies or repeatable data to reduce workflow
duration.

``` yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.12'
    cache: pip
```

Use caches for dependencies that are expensive to download and safe to
reuse. Cache keys should reflect dependency inputs, such as a lockfile
or requirements file. Do not treat caches as authoritative artifacts or
store credentials in them.

# 7. Matrix strategies

A matrix runs the same job for multiple combinations.

## One dimension

``` yaml
strategy:
  matrix:
    python-version: ['3.10', '3.11', '3.12']

steps:
  - uses: actions/setup-python@v5
    with:
      python-version: ${{ matrix.python-version }}
```

Use it to test supported runtime versions.

## Multiple dimensions

``` yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    python-version: ['3.11', '3.12']
```

This creates four combinations (2 operating systems × 2 Python
versions).

## Include and exclude

``` yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    python-version: ['3.11', '3.12']
    exclude:
      - os: windows-latest
        python-version: '3.11'
    include:
      - os: ubuntu-latest
        python-version: '3.12'
        extra-check: true
```

`exclude` removes combinations; `include` adds properties to matching
combinations or adds combinations according to matrix matching rules.
Use these when not every combination is valid or some combinations need
special configuration.

## Fail-fast and parallel limit

``` yaml
strategy:
  fail-fast: false
  max-parallel: 2
  matrix:
    python-version: ['3.10', '3.11', '3.12']
```

-   `fail-fast: true` (default) cancels in-progress matrix jobs when a
    matrix job fails.
-   `fail-fast: false` lets the other matrix jobs continue.
-   `max-parallel` limits concurrent matrix jobs.

Use `fail-fast: false` when results from every combination matter; use
`max-parallel` to manage runner capacity or external rate limits.

# 8. Reusable workflows

Reusable workflows centralize a workflow that multiple callers need. The
called workflow declares `workflow_call`.

``` yaml
# .github/workflows/reusable-build.yml
name: Reusable build
on:
  workflow_call:
    inputs:
      runtime:
        required: true
        type: string

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build runtime: ${{ inputs.runtime }}"
```

Caller:

``` yaml
# .github/workflows/call-reusable.yml
name: Call reusable build
on:
  workflow_dispatch:

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
    with:
      runtime: python
```

Use reusable workflows for common multi-job processes such as build,
test, scan, or deployment. Inputs configure behavior; outputs return
declared values; secrets can be passed explicitly or, where appropriate,
with `secrets: inherit`. Keep permissions least-privilege.

A reusable workflow can contain jobs. A composite action packages steps
for use inside a job; these are different mechanisms.

# 9. Environments and approvals

A GitHub Environment represents a deployment target and can contain
environment-specific variables/secrets and protection rules such as
required reviewers and branch restrictions.

The practiced mapping:

  Branch   Environment
  -------- -------------
  `dev`    `DEV`
  `uat`    `UAT`
  `main`   `PROD`

Static environment:

``` yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: PROD
    steps:
      - run: echo "Deploying to production"
```

Dynamic environment selection using a job output:

``` yaml
jobs:
  select-environment:
    runs-on: ubuntu-latest
    outputs:
      environment: ${{ steps.choose.outputs.environment }}
    steps:
      - id: choose
        run: |
          if [[ "$GITHUB_REF_NAME" == "dev" ]]; then
            echo "environment=DEV" >> "$GITHUB_OUTPUT"
          elif [[ "$GITHUB_REF_NAME" == "uat" ]]; then
            echo "environment=UAT" >> "$GITHUB_OUTPUT"
          elif [[ "$GITHUB_REF_NAME" == "main" ]]; then
            echo "environment=PROD" >> "$GITHUB_OUTPUT"
          else
            echo "Unsupported branch" >&2
            exit 1
          fi

  deploy:
    needs: select-environment
    runs-on: ubuntu-latest
    environment: ${{ needs.select-environment.outputs.environment }}
    steps:
      - run: echo "Deploying to selected environment"
```

The deployment job must explicitly declare `environment:` for that
environment's protection rules to apply.

Two separate gates: 1. PR review approves a proposed code change for
merging. 2. Environment approval authorizes a deployment job to proceed.

Recommended starting policy: DEV automatic; UAT controlled/optionally
reviewed; PROD protected with required reviewers and branch
restrictions.

# 10. Branch protection, CODEOWNERS, and rulesets

Branch protection/rulesets govern changes to important branches.

Common controls: - Require PR before merging. - Require one or more
approving reviews. - Dismiss stale approvals when the reviewed diff
changes. - Require approval of the most recent reviewable push. -
Require Code Owner review. - Require status checks. - Require branch to
be up to date (strict requirement). - Require conversation resolution. -
Require signed commits. - Require linear history. - Restrict who can
push or bypass rules. - Block force pushes and branch deletion. -
Require successful deployments where configured.

## CODEOWNERS

Example `.github/CODEOWNERS`:

``` text
# Replace with actual GitHub users/teams
.github/workflows/ @ORG/platform-team
infra/              @ORG/cloud-team
```

This maps paths to owners and can request their review. Enable the Code
Owner review requirement if owner approval must be mandatory.

## Stale approval vs latest-push approval

-   Dismiss stale approvals: an approval is dismissed when a new commit
    changes the reviewed diff.
-   Require approval of the most recent reviewable push: someone other
    than the latest pusher must approve the latest reviewable changes.
    These are separate controls.

## Strict vs loose status checks

-   Strict: PR branch must be up to date with target branch before
    merging.
-   Loose: checks may pass without requiring the PR branch to be updated
    to the latest target state.

## Merge methods

-   Merge commit: preserves branch history and adds a merge commit; can
    create non-linear history.
-   Squash merge: combines PR commits into one commit on the target.
-   Rebase merge: replays commits on the target and creates new commit
    hashes.

If linear history is required, configure compatible merge methods.
Squash merge is often a simple way to keep the target branch history
clean, subject to team policy.

## Rulesets

Rulesets can target branches, tags, or pushes and can be evaluated or
actively enforced. Multiple applicable rulesets aggregate. If one
requires one approval and another requires two approvals plus signed
commits, the effective requirements include two approvals and signed
commits.

Review bypass lists carefully. A bypass is a privileged exception, not a
normal development path.

# 11. GITHUB_TOKEN and permissions

GitHub automatically creates a repository-scoped `GITHUB_TOKEN` for
workflow use. Minimize its permissions.

``` yaml
permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - run: echo "Publish package"
```

Common scopes:

  -----------------------------------------------------------------------
  Scope                               Typical capability
  ----------------------------------- -----------------------------------
  `contents: read`                    Read repository contents; commonly
                                      needed for private checkout.

  `contents: write`                   Modify repository contents.

  `pull-requests: write`              Manage PR resources.

  `issues: write`                     Create/update issues.

  `packages: write`                   Publish supported GitHub packages.

  `id-token: write`                   Request a GitHub OIDC token.
  -----------------------------------------------------------------------

When explicit permissions are set, unspecified scopes are generally set
to `none`. Job-level permissions can narrow/override workflow-level
permissions. Each job receives a token with the applicable permissions.

A practice demonstrated that `pull-requests: write` alone did not
authorize an operation that created an issue; `issues: write` was also
required. Grant the scope for the resource/action actually being used.

`id-token: write` only allows requesting an OIDC token. It does not
itself grant Azure resource permissions.

# 12. Azure authentication with OIDC

OpenID Connect (OIDC) allows a GitHub Actions workflow to obtain
short-lived Azure credentials through Microsoft Entra ID without storing
a long-lived Azure client secret in GitHub.

Required components: 1. Entra application registration/service
principal. 2. Federated identity credential (FIC). 3. Workflow
permission `id-token: write`. 4. Azure RBAC assignment at the required
scope. 5. Azure login action to exchange the GitHub identity token for
an Azure access token.

Example structure:

``` yaml
permissions:
  contents: read
  id-token: write

jobs:
  azure:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Azure login
        uses: Azure/login@v3
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Verify login
        run: az account show
```

Use the Entra **Application (client) ID**, tenant ID, and subscription
ID as appropriate. Do not substitute the service principal object ID for
the client ID.

Example FIC subjects:

Branch-based:

``` text
repo:OWNER/REPOSITORY:ref:refs/heads/dev
```

Environment-based:

``` text
repo:OWNER/REPOSITORY:environment:PROD
```

Issuer, subject, and audience must match the GitHub token and FIC
configuration. Branch-based trust is tied to a branch. Environment-based
trust is tied to a GitHub Environment; configure environment branch
restrictions and reviewers as well.

Separate Entra applications/identities per environment can provide
stronger isolation. If an application is shared, configure FICs and RBAC
carefully.

Authentication is not authorization: OIDC proves the workload identity;
Azure RBAC determines what it may do and at which scope. Successful
`az login` does not mean permission to deploy every resource.

**Practice boundary:** The workflow structure was reviewed, but actual
Azure login/deployment was not validated because the Azure subscription,
Entra app, FIC, and RBAC access were not available.

# 13. Concurrency

Concurrency prevents overlapping workflow/job executions in the same
concurrency group.

``` yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    concurrency:
      group: deploy-${{ github.ref }}
      cancel-in-progress: false
    steps:
      - run: echo "Deploy"
```

-   Same group: runs compete for the same concurrency slot.
-   `cancel-in-progress: false`: current run continues; a newer run can
    wait as pending.
-   `cancel-in-progress: true`: a new run can cancel an in-progress run
    in the same group.
-   GitHub retains at most one pending run for a group; a newer pending
    run can replace an older one. This is not a guaranteed FIFO queue.
-   Different groups can run independently.
-   Concurrency is scoped to a repository, not across repositories.

For deployments, not cancelling an active deployment is often safer. Put
concurrency at the deploy job if build/test jobs can run independently.
Concurrency is not a full release queue or rollback system.

# 14. Runners

A runner is the compute machine that executes a job.

## GitHub-hosted

GitHub manages the machine. Hosted runners are convenient and normally
use fresh runner instances for jobs. Tool versions on runner images can
change, so explicitly install/pin tools when reproducibility matters.
Files do not automatically transfer between jobs.

## Self-hosted

The organization manages the runner. Use it for private network access,
custom hardware/software, or special operational requirements.

Security considerations: - Treat untrusted PR code as hostile. - Do not
run untrusted contributions on persistent, privileged self-hosted
runners. - Restrict runner groups and repository access. - Patch and
monitor hosts. - Avoid leaving credentials or sensitive workspace data
behind.

Self-hosted runner installation was not practiced because no runner was
available; the concept and security implications were reviewed.

# 15. Git collaboration workflow

The practice repository branch model:

-   `dev`: development integration.
-   `uat`: user acceptance testing/pre-production.
-   `main`: production.

Protected branches require PRs rather than direct pushes.

## Clone and tracking branch

``` bash
git clone <REPOSITORY_URL>
cd devops-ai-engineering-lab
git switch --track origin/dev
```

`git clone` initializes the local repository and fetches remote
references. No separate `git init` is needed. Remote-tracking refs such
as `origin/dev` are fetched, but a local branch is not necessarily
created for every remote branch.

## Feature branch workflow

``` bash
git switch dev
git pull origin dev
git switch -c feature/my-change

# Edit files
git add .
git commit -m "Add my change"
git push -u origin feature/my-change
```

Open a PR from the feature branch into `dev`. After reviews and required
checks pass, merge it.

## Update a feature branch

Merge latest DEV:

``` bash
git switch dev
git pull origin dev
git switch feature/my-change
git merge dev
git push
```

Or rebase if team policy allows:

``` bash
git switch dev
git pull origin dev
git switch feature/my-change
git rebase dev
git push --force-with-lease
```

Rebase rewrites commit hashes. Do not rebase shared branches casually.
Use `--force-with-lease` rather than blind `--force` when a force update
is allowed and appropriate.

## Promotion flow

``` text
feature branch → PR → dev
dev            → PR → uat
uat            → PR → main
```

This simple flow requires release discipline. If DEV contains unfinished
work, merging all of DEV into UAT can promote unfinished changes.
Consider release branches, feature flags, or selective promotion.

Local UAT/main branches are optional for daily work; a developer can
mainly use local `dev` and feature branches.

# 16. Git recovery, revert, and cherry-pick

## `git reset`

Moves the current branch pointer and can change the index/working tree.

``` bash
git reset --hard HEAD~1
```

This removes the latest commit from the current local branch history and
resets tracked working-tree changes. It is destructive to uncommitted
changes. If the commit was pushed, histories diverge and a force update
may be required. Avoid on shared/protected branches.

## `git revert`

Creates a new commit that reverses an earlier commit:

``` bash
git revert <commit-id>
git push
```

Prefer this for shared/pushed history because it preserves the original
history and records the correction.

For a merge commit, select the mainline parent (commonly parent 1, after
verifying the graph):

``` bash
git revert -m 1 <merge-commit-id>
```

## Recovery process

If a bad change reaches a shared branch: 1. Identify the problematic
commit/merge. 2. Decide whether to remove the feature, fix it, or
correct environment configuration. 3. Create a branch from the correct
baseline. 4. Revert or fix the change. 5. Push and open a PR. 6. Run
checks and obtain approvals. 7. Promote the correction through the
required environments. 8. Redeploy and validate service health.

Do not revert an entire feature if the code is correct and only a UAT
setting is wrong; fix the environment configuration.

## Cherry-pick

Cherry-pick applies selected commit changes to the current branch and
creates new commit hash(es).

``` bash
git switch uat
git pull origin uat
git switch -c release/selected-feature
git cherry-pick <commit-id>
git push -u origin release/selected-feature
```

Open a PR into UAT. Use cherry-pick for selective promotion when only
certain independent DEV changes are ready. Include dependencies if the
selected commit relies on earlier commits.

For a consecutive range:

``` bash
git cherry-pick <oldest-commit>^..<newest-commit>
```

For a production hotfix, branch from the production baseline, fix and PR
to `main`, then propagate the fix back to DEV and relevant release
branches so it is not lost later.

# 17. Deployment and rollback strategies

A Git rollback and an application rollback are not the same: - Git
revert changes source history. - Deployment rollback restores a
previously working deployed version/configuration. - Data changes or
external side effects may not be reversible by redeploying old code.

Common strategies:

1.  **Redeploy previous versioned artifact:** Build once, store a
    versioned artifact, and promote that same artifact through
    environments. On failure, redeploy the last known-good artifact.
2.  **Git revert and redeploy:** Revert through a PR, build corrected
    source, and deploy it.
3.  **Restore infrastructure configuration:** Restore intended
    configuration, inspect `terraform plan`, and apply through the
    approved process. Terraform has no universal one-click undo; inspect
    state and real infrastructure.
4.  **Blue-green/slot strategy:** For supported workloads, deploy to an
    alternate slot/environment and switch traffic after validation.

Examples:

  -----------------------------------------------------------------------
  Workload                            Recovery approach
  ----------------------------------- -----------------------------------
  ADF                                 Restore prior ARM
                                      template/configuration and
                                      redeploy. This does not reverse
                                      data already processed or external
                                      side effects.

  Synapse                             Restore previous workspace
                                      deployment artifacts/configuration
                                      and redeploy.

  Azure Web App                       Redeploy previous package or use
                                      deployment slots/controlled slot
                                      swap where configured.

  Terraform infrastructure            Restore configuration, review plan,
                                      apply intended transition.

  Kubernetes/container                Redeploy previous image/tag or use
                                      platform rollout recovery.
  -----------------------------------------------------------------------

A successful deployment task does not prove the application is healthy.
Add health probes, smoke tests, startup checks, telemetry/log checks,
and critical dependency checks. Choose rollback versus roll-forward
based on failure type, data compatibility, and operational risk.

# 18. Workflow and supply-chain security

Application security scanners do not automatically secure the workflow
definition. Protect workflow code, permissions, action dependencies, and
event handling too.

## Pin third-party actions

A tag such as `@v4` is convenient but can move. A verified full
40-character commit SHA pins a specific commit.

``` yaml
# Illustrative only: replace with a verified full SHA.
- uses: actions/checkout@<FULL_40_CHARACTER_COMMIT_SHA> # v4
```

Before using an action: 1. Verify publisher/owner. 2. Inspect the
expected repository and source. 3. Review maintenance, releases,
advisories, and security history. 4. Verify the exact release/commit. 5.
Pin the full SHA where policy requires. 6. Update deliberately to adopt
security fixes.

A trusted publisher does not guarantee every release is safe.

## Least privilege and secrets

Grant only necessary token scopes. Never print secrets, expose them only
to steps that need them, and avoid passing them to untrusted code.
Prefer short-lived credentials when possible.

## Script injection

Untrusted event data includes PR titles, branch names, commit messages,
issue titles, and other user-controlled fields.

Risky:

``` yaml
- name: Print PR title
  run: echo "${{ github.event.pull_request.title }}"
```

GitHub substitutes the expression into the shell script before the shell
executes it. A malicious title may break the intended string and inject
shell syntax.

Safer:

``` yaml
- name: Print PR title
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    echo "$PR_TITLE"
```

Passing the value as environment data and using quoted shell expansion
prevents its contents from being parsed as shell syntax in this example.
Continue to validate input and avoid using untrusted values to construct
commands, paths, or queries.

## Protect workflow files

Use PR review and, where appropriate, CODEOWNERS for
`.github/workflows/`, deployment scripts, and infrastructure
configuration. A workflow change can alter executed code and credential
access.

# 19. Pull-request security

A fork PR can be created by someone without write access to the base
repository. Workflows triggered by PR activity must treat code and event
data as untrusted.

For `pull_request` workflows: - Run build, tests, lint, and required
scans. - Do not expose Azure deployment credentials or sensitive tokens
to untrusted PR code. - Keep `GITHUB_TOKEN` permissions minimal. - Avoid
privileged self-hosted runners for untrusted code. - Do not execute
untrusted PR code in a privileged workflow context.

GitHub normally restricts secrets and write permissions for
fork-originated PR workflows, but workflow design must still be safe.

## `pull_request_target` warning

`pull_request_target` runs in the base repository context and can have
access to base-repository privileges. Checking out and executing
untrusted PR code in this context can expose secrets or write
permissions. Do not use it casually; never run untrusted PR code with
privileged credentials.

## Separate validation from deployment

  -----------------------------------------------------------------------
  Event                   Purpose                 Deployment credentials
  ----------------------- ----------------------- -----------------------
  `pull_request`          Build, test, lint, scan No

  Push to `dev` after     DEV deployment          DEV identity only
  merge                                           

  Push to `uat` after     UAT deployment          UAT identity only
  promotion                                       

  Push to `main` after    PROD deployment         PROD identity,
  promotion                                       protected by approval
  -----------------------------------------------------------------------

PR review and environment deployment approval are separate gates.

# 20. SonarQube, Dependabot, and Apiiro

These tools are already integrated in the project. The learning goal is
to understand their pipeline results and enforcement, not to recreate
integrations.

## SonarQube

Two distinct responsibilities: 1. **Analysis step:** scans code and
publishes analysis results. 2. **Quality Gate step:** waits
for/evaluates the configured Quality Gate and returns success/failure.

Verify: - Analysis reaches the intended SonarQube project. - The Quality
Gate step waits for the result and fails when the gate fails. - The
result is visible as a GitHub Actions check on the PR. - The correct
check is configured as required in branch protection/rulesets if failure
must block merging. - The actual gate criteria are understood (new-code
conditions, vulnerabilities, bugs, coverage, etc.).

A scan running is not enough. The Quality Gate result must be connected
to the required merge check. Do not assume particular severity
thresholds unless configured.

## Dependabot

Dependabot can identify dependency updates and create PRs, depending on
repository configuration. Route those PRs through the same CI checks,
reviews, and branch protections. Do not merge updates solely because
they were automated.

## Apiiro

Apiiro is already integrated. Confirm its actual configured checks,
policy results, and enforcement points from the project. Do not assume
it blocks merges unless that behavior is configured and visible.

# 21. Applying the concepts to the Azure project

Technologies discussed: - Azure Data Factory ARM template deployments. -
Azure Synapse deployments. - Azure Web App deployments. - SonarQube
analysis and Quality Gate. - Dependabot and Apiiro (already integrated).

Conceptual release flow:

``` text
Feature branch
     |
     v
Pull Request
     |
     +--> Build / validate
     +--> Unit tests
     +--> SonarQube analysis
     +--> SonarQube Quality Gate
     +--> Other configured security checks
     |
     v
Required checks + review approval
     |
     v
Merge to dev
     |
     v
DEV deployment (DEV environment / DEV identity)
     |
     v
Promotion PR: dev → uat
     |
     v
UAT checks and approvals
     |
     v
UAT deployment (UAT environment / UAT identity)
     |
     v
Promotion PR: uat → main
     |
     v
PROD approval
     |
     v
PROD deployment (PROD environment / PROD identity)
     |
     v
Post-deployment health checks
```

The real project may split ADF, Synapse, and Web App into separate
workflows/jobs according to ownership, release cadence, and
dependencies.

## Artifact promotion

Where supported, build and validate a release artifact once and promote
the same immutable artifact through DEV, UAT, and PROD. Keep
environment-specific configuration separate and apply it deliberately at
deployment time.

ADF/Synapse deployable outputs may be generated templates/packages
rather than conventional application binaries. Web App output may be a
versioned package or image. Confirm the exact artifact format and
deployment tasks used in the project.

## Identity separation

Use separate DEV/UAT/PROD GitHub Environments and appropriately isolated
Azure identities/RBAC scopes. Use OIDC where supported. Protect UAT/PROD
with reviewer and branch restrictions.

**Practice limitation:** Azure OIDC YAML and architecture were reviewed,
but real Azure authentication/deployment was not completed because
subscription, Entra application, FIC, and RBAC access were unavailable.
Existing SonarQube, Dependabot, and Apiiro integrations were
acknowledged as already present.

# 22. Troubleshooting

Check in this order:

1.  Did the event match the trigger, branch, path, and activity filters?
2.  Is YAML valid and stored under `.github/workflows/`?
3.  Does the job have the minimum required token permissions?
4.  Is the runner available and does it have required tools/network
    access?
5.  Was the correct repository/ref checked out?
6.  Are tool/dependency versions installed as expected?
7.  Does the event provide the context property being referenced?
8.  Are variables/secrets stored at the correct repository,
    organization, or environment scope?
9.  Did a `needs` dependency fail or get skipped?
10. Was the artifact uploaded with the expected name/path and downloaded
    by the dependent job?
11. Is the deployment job attached to the intended GitHub Environment?
12. Is it waiting for environment approval?
13. Do OIDC `id-token: write`, FIC issuer/subject/audience, IDs, and
    RBAC assignments match?
14. Is another run holding the same concurrency group?
15. Did SonarQube, Azure, or another external service reject the
    request?
16. Did deployment succeed but application health validation fail?

Start with the first failing step and inspect its complete log context.
Later failures may be consequences of the first failure.

# 23. Command and expression reference

## Git commands

``` bash
git clone <REPOSITORY_URL>
git switch --track origin/dev

git switch dev
git pull origin dev
git switch -c feature/my-change

git add .
git commit -m "Describe change"
git push -u origin feature/my-change

git switch feature/my-change
git merge dev

git revert <commit-id>
git revert -m 1 <merge-commit-id>  # verify mainline parent first

git cherry-pick <commit-id>
git cherry-pick <oldest-commit>^..<newest-commit>

git log --oneline --graph --decorate
```

## Common expressions

``` yaml
${{ github.actor }}
${{ github.ref }}
${{ github.ref_name }}
${{ github.event_name }}
${{ github.repository }}
${{ vars.CONFIG_NAME }}
${{ secrets.SECRET_NAME }}
${{ needs.job_id.outputs.output_name }}
${{ matrix.runtime }}
```

GitHub expressions are evaluated by GitHub Actions. Shell variables such
as `$NAME` are expanded by the runner's shell. Map values through `env:`
when shell access is required.

# 24. Practice workflow inventory

The practice YAML files remain the executable examples in
`.github/workflows/`. This index records the concepts covered.

  ----------------------------------------------------------------------------------
  File                                           Main concept
  ---------------------------------------------- -----------------------------------
  `practice-01-push.yml`                         Push trigger

  `practice-02-pull-request.yml`                 Pull request trigger

  `practice-03-branch-path-filters.yml`          Branch and path filters

  `practice-04-manual-trigger.yml`               Manual `workflow_dispatch`

  `practice-05-job-dependencies.yml`             `needs` dependencies

  `practice-06-parallel-jobs.yml`                Parallel jobs

  `practice-07-conditions-expressions.yml`       Conditions and expressions

  `practice-08-contains-condition.yml`           `contains()`

  `practice-09-startswith-condition.yml`         `startsWith()`

  `practice-10-status-functions.yml`             Status functions

  `practice-11-cancelled-condition.yml`          Cancellation handling

  `practice-12-environment-variables.yml`        Environment variables

  `practice-13-github-vars.yml`                  GitHub configuration variables

  `practice-14-github-secrets.yml`               Secrets

  `practice-15-job-outputs.yml`                  Job outputs

  `practice-16-artifacts.yml`                    Artifacts

  `practice-17-caching.yml`                      Dependency caching

  `practice-18-matrix-strategy.yml`              Matrix basics

  `practice-19-matrix-include-exclude.yml`       Matrix include/exclude

  `practice-20-matrix-os.yml`                    Matrix operating systems

  `practice-21-matrix-multiple-dimensions.yml`   Multiple matrix dimensions

  `practice-22-complete-matrix.yml`              Matrix options and behavior

  `reusable-build.yml`                           Reusable workflow definition

  `practice-23-call-reusable.yml`                Calling reusable workflow

  `practice-24-environments.yml`                 GitHub Environments

  `practice-25-permissions.yml`                  `GITHUB_TOKEN` permissions

  `practice-26-azure-oidc.yml`                   Azure OIDC structure

  `practice-27-concurrency.yml`                  Concurrency
  ----------------------------------------------------------------------------------

Additional topics reviewed conceptually: - Branch protection,
CODEOWNERS, required checks, rulesets, bypass, linear history,
squash/rebase merge. - GitHub-hosted vs self-hosted runners. - Clone,
remote-tracking branches, feature workflow, merge vs rebase. - Reset vs
revert, cherry-pick, selective release, hotfix propagation. - Deployment
rollback and post-deployment health checks. - SHA pinning, secret
protection, script injection, third-party action review, fork PR
security. - SonarQube Quality Gate enforcement.

# 25. Production readiness checklist

## Workflow design

-   [ ] Triggers match intended branches/events.
-   [ ] Build, test, scan, package, and deploy responsibilities are
    clear.
-   [ ] Independent checks run in parallel where useful.
-   [ ] Required jobs depend on all required checks.
-   [ ] Outputs and artifacts are used for the right purpose.
-   [ ] Tool/dependency versions are controlled where reproducibility
    matters.

## Repository governance

-   [ ] DEV/UAT/PROD branches are protected.
-   [ ] PR review requirements are configured.
-   [ ] CODEOWNERS covers sensitive workflow/deployment paths where
    appropriate.
-   [ ] Required checks include CI and Quality Gate results.
-   [ ] Merge methods align with linear-history policy.
-   [ ] Ruleset bypass access is limited and reviewed.

## Identity and secrets

-   [ ] Workflow/job permissions follow least privilege.
-   [ ] No secrets are printed or placed in artifacts.
-   [ ] Fork PR workflows do not receive deployment credentials.
-   [ ] Third-party actions are reviewed and pinned to verified SHAs as
    required.
-   [ ] Azure OIDC issuer/subject/audience are correct.
-   [ ] Azure RBAC scope is no broader than necessary.
-   [ ] DEV/UAT/PROD identities are appropriately isolated.

## Deployment safety

-   [ ] Deployment jobs use the correct GitHub Environment.
-   [ ] UAT/PROD reviewers and branch restrictions are configured.
-   [ ] Concurrency prevents unsafe overlapping deployments.
-   [ ] A known-good artifact/version can be redeployed.
-   [ ] Environment-specific configuration is controlled.
-   [ ] Post-deployment health checks run.
-   [ ] Rollback/roll-forward responsibilities are documented.

## Security checks

-   [ ] SonarQube analysis publishes results.
-   [ ] Quality Gate failure is a required PR check when policy requires
    blocking merges.
-   [ ] Dependabot PRs pass normal validation and review.
-   [ ] Apiiro's configured findings/policy checks are visible and
    enforced at the intended stage.
-   [ ] Untrusted event values are not directly interpolated into shell
    scripts.
-   [ ] `pull_request_target` is not used to execute untrusted PR code
    with privileged access.

------------------------------------------------------------------------

## Final learning summary

The journey progressed from basic triggers to multi-job workflows,
conditions, variables/secrets, outputs, artifacts, caching, matrices,
reusable workflows, environments, repository governance, token
permissions, Azure OIDC, concurrency, runners, Git
collaboration/recovery, deployment rollback, and workflow security.

**Core enterprise principle:** Validate changes before merge, protect
deployment credentials, promote controlled artifacts through protected
environments, grant each job only the permissions it needs, and verify
application health after deployment.

Keep the practice YAML files as executable examples and use this guide
as the conceptual index and review reference. Update it when project
deployment tasks, policies, action versions, or Azure authentication
requirements change.
