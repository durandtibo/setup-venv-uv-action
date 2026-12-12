# GitHub Configuration

This directory contains GitHub-specific configuration files that control the
behavior of this repository's automation, issue tracking, and CI/CD pipelines.

## Directory Structure

```text
.github/
├── ISSUE_TEMPLATE/                    # Issue templates
│   ├── bug-report.yml                 # Bug report form template
│   └── feature-request.yml            # Feature request form template
├── workflows/                         # GitHub Actions workflow definitions
│   ├── ci.yaml                        # Main CI pipeline (format + tests)
│   ├── lib-get-test-matrix.yaml       # Loads the OS and Python version matrices
│   ├── ci-format.yaml                 # Formatting checks
│   ├── ci-export.yaml                 # Checks the files shipped to the consumers
│   ├── ci-action.yaml                 # Tests the action (checkout or last release)
│   ├── nightly.yaml                   # Scheduled nightly test runs
│   ├── ci-verify-workflows.yaml       # Validates workflow file syntax
│   ├── security-scorecard.yaml        # OSSF Scorecard analysis
│   ├── security-dependency-review.yaml # Reviews dependencies changed by a PR
│   ├── bot-cancel-stale-queued-runs.yaml # Cleans up queued workflow runs
│   ├── bot-format-files.yaml          # Weekly formatting PR
│   ├── bot-pin-action.yaml            # Weekly PR pinning actions to SHAs
│   ├── bot-report-queued-runs.yaml    # Hourly report of the queued runs
│   └── bot-sync-shared-makefile.yaml  # Weekly PR syncing the .make subtree
├── CODEOWNERS                         # Code owners
├── dependabot.yml                     # Dependabot configuration
└── PULL_REQUEST_TEMPLATE.md           # Template for pull request descriptions
```

## Workflows Overview

### Primary Workflows

#### CI (ci.yaml)

- **Trigger**: Push/PR to main branch, nightly schedule, manual dispatch
- **Purpose**: Main continuous integration pipeline
- **Jobs**: Calls lib-get-test-matrix, ci-format, ci-export and ci-action workflows
- **Permissions**: set per job (`contents: read`)

#### Format (ci-format.yaml)

- **Trigger**: Called by CI workflow, manual dispatch
- **Purpose**: Checks that YAML, Makefile, shell, and Markdown files follow the
  formatting rules, and that the README matches `action.yaml`
- **Jobs**: `format` runs `make format`, then fails if `git diff` shows
  changes. `lint` runs `make lint` (yamllint, checkmake, shellcheck,
  markdownlint and actionlint, configured by `.yamllint.yaml` and
  `.markdownlint.json`), then `make check-readme`, which fails when the inputs,
  the outputs or the defaults of `action.yaml` differ from the README tables
- **Permissions**: `contents: read`

#### Test Action (ci-action.yaml)

- **Trigger**: Called by the CI workflow (`use-released: false`) and by the
  nightly workflow (`use-released: true`), and manual dispatch with the
  `use-released` input (the `get-matrix` job then loads the matrix itself)
- **Purpose**: Tests the action using the current repository code (`uses: ./`),
  or the last published release with `use-released: true`
- **Config**: The OS and Python version lists come from
  `durandtibo/workflow-config-action`
- **Jobs**: split in two levels, as described in `CLAUDE.md` (the workflow file
  is the list of jobs):
  - **general behaviour**, on the full matrix, the same on pull requests, pushes
    and the schedule: `test` (default usage and the four outputs, on every OS of
    the config), `test-python-version` (every OS x every standard Python version
    of the config), `test-usage-package` (a package version, on every OS)
  - **shipped = tested**: `test-export` runs the action from the exported
    archive (`git archive --worktree-attributes HEAD`), on the checkout only
  - **edge cases**, on one runner (`ubuntu-latest`), one job per input, invalid
    value or unusual situation, in these groups:
  - versions: the `.python-version` file of the project (empty
    `python-version`), `uv-version`
  - installation inputs: `install-args`, the `package-*` inputs (including
    the `package-installed` output and the skipped versions, as the rows of
    the `test-package` matrix), `extra-packages`
  - `invoke-tasklib`: the version read from `uv.lock`, a missing entry, a
    dependency group that is excluded, the project that is `invoke-tasklib`
    itself (installed in editable mode)
  - project location: `working-directory` and the missing project files
  - `enable-cache` and the `cache-hit` output
  - validation: one matrix case per invalid value, and the ignored inputs
- **Permissions**: `contents: read`

#### Check Export (ci-export.yaml)

- **Trigger**: Called by CI workflow, manual dispatch
- **Purpose**: `make check-export` checks that `git archive` (what consumers of a release get) has
  the files the action needs, not the directories unused at runtime, and stays small, because
  `uses: ./` runs the whole checkout and hides a file that `.gitattributes` ignores by mistake
- **Permissions**: `contents: read`

### Scheduled Workflows

#### Nightly Tests (nightly.yaml)

- **Trigger**: Daily at 10:30 AM UTC, manual dispatch
- **Purpose**: Regular testing to catch issues early
- **Jobs**: Calls ci-action with `use-released: true`, which tests the last
  published release, what consumers run, to detect regressions caused by
  upstream changes (`uv`, `setup-uv`, `invoke-tasklib`) (ci.yaml runs the current code nightly
  at 9:10 AM UTC; no format check: formatting does not change with time)
- **Permissions**: `contents: read`

#### Cancel Stale Queued Runs (bot-cancel-stale-queued-runs.yaml)

- **Trigger**: Hourly, manual dispatch
- **Purpose**: Cleanup queued workflow runs to save resources
- **Uses**: durandtibo/cancel-queued-runs-action
- **Permissions**: `actions: write`, `contents: read`

#### Bot Workflows (bot-*.yaml)

- **bot-format-files.yaml**: Fridays at 6:00 AM UTC, opens a PR when files
  drifted out of format
- **bot-pin-action.yaml**: Wednesdays at 8:00 AM UTC, opens a PR that pins
  actions to commit SHAs with ratchet
- **bot-report-queued-runs.yaml**: Hourly, lists the queued workflow runs of
  each public repository of a user in the job summary (the token comes from
  the GitHub App, so the job has no `GITHUB_TOKEN` permission)
- **bot-sync-shared-makefile.yaml**: Wednesdays at 6:00 AM UTC, opens a PR that
  syncs the `.make` subtree from durandtibo/shared-makefiles (runs
  `make self-update` twice, in case the target itself is updated)

### Validation Workflows

#### Verify Workflows (ci-verify-workflows.yaml)

- **Trigger**: Pull requests, pushes to main, manual dispatch
- **Purpose**: Validates workflow file syntax and structure
- **Uses**: durandtibo/verify-github-workflow-action
- **Permissions**: `contents: read`

#### Scorecard (security-scorecard.yaml)

- **Trigger**: Pushes to main, weekly schedule, branch protection changes,
  manual dispatch
- **Purpose**: Runs the OSSF Scorecard analysis and uploads the results to the
  code-scanning dashboard

#### Dependency Review (security-dependency-review.yaml)

- **Trigger**: Pull requests
- **Purpose**: Surfaces known-vulnerable dependencies introduced by a PR

## Issue Templates

### Bug Report (ISSUE_TEMPLATE/bug-report.yml)

Structured form for reporting bugs with fields for:

- Bug description with workflow YAML and error logs
- Environment details (action version, runner OS, etc.)

### Feature Request (ISSUE_TEMPLATE/feature-request.yml)

Form for proposing new features with fields for:

- Feature description and motivation
- Alternative solutions considered
- Additional context

## Pull Request Template

The `PULL_REQUEST_TEMPLATE.md` provides a standardized format for PRs including:

- Description of changes
- Checklist for code review, testing, and documentation

## Dependabot

The `dependabot.yml` configures automatic dependency updates for:

- GitHub Actions: Weekly updates for action versions in workflows

`bot-pin-action.yaml` also updates the action pins (with `ratchet`). Whether
both are needed is not decided.

## Workflow Dependencies

```text
ci.yaml
├─→ lib-get-test-matrix.yaml (OS and Python versions)
├─→ ci-format.yaml (make format + git diff, lint, README check)
├─→ ci-export.yaml (exported files)
└─→ ci-action.yaml (use-released: false, test with current code)

nightly.yaml
├─→ lib-get-test-matrix.yaml
└─→ ci-action.yaml (use-released: true, test with published version)
```

## Testing Strategy

The action is tested by one workflow, `ci-action.yaml`, in two modes selected by
its input `use-released`:

1. **Current code** (`use-released: false`): Tests the code under review with
   `uses: ./`, on every pull request, push and nightly run of `ci.yaml`
2. **Last release** (`use-released: true`, called by `nightly.yaml`): Tests the
   published action version, to detect regressions caused by upstream changes

Each job has a `local` and a `released` step, selected by `if`, so the two modes
cannot drift apart. A job that tests an input added after the last release has
`if: ${{ !inputs.use-released }}` until the release is bumped.

The general behaviour runs on the full OS matrix (and the Python versions where
it applies). The edge cases run on one runner, or on `os_latest` (Linux and
macOS) when they depend on the OS. Both lists come from
`durandtibo/workflow-config-action` through `lib-get-test-matrix.yaml`.

## Permissions

All workflows follow the principle of least privilege:

- **Read-only by default**: Most workflows only need `contents: read`
- **Actions write**: Required for workflows that manage other workflow runs
- **Explicit permissions**: Each workflow declares exactly what it needs

## Workflow Dispatch

Workflows that are entry points, and reusable workflows without inputs
(`ci-format.yaml`, `lib-get-test-matrix.yaml`), support manual triggering via
`workflow_dispatch`. `ci-action.yaml` also has `workflow_dispatch`, with the
`use-released` input, and loads the matrix itself in that case. Manual
triggering enables:

- On-demand testing during development
- Manual verification before releases
- Troubleshooting and debugging

## Contributing

When adding or modifying workflows:

1. Follow the existing naming convention (lowercase with hyphens)
2. Add comprehensive comments explaining the workflow purpose
3. Document all inputs and permissions
4. Test with `ci-verify-workflows.yaml` before committing
5. Update this README if adding new workflows

## References

- [GitHub Actions
  Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax
  Reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Dependabot Configuration
  Options](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)
