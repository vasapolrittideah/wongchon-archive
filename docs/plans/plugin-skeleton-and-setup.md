# Plan: plugin skeleton and setup

Author: Vasapol Rittideah

Status: `Draft`

Spec: [`docs/specs/plugin-skeleton-and-setup.md`](../specs/plugin-skeleton-and-setup.md)

## Tasks

Tasks are tracked in the [wongchon](https://github.com/users/vasapolrittideah/projects/5) GitHub Project under the `plugin-skeleton-and-setup` milestone. Each task is 1 PR, in this order, except task 17, which checks the plugin in another repository and has no PR. Each Issue states its result, requirements, files, proof, owner action, and the Issues that block it.

### Task 1: Allow backticks in quoted PR titles in the review guard

- Result: The review guard allows `gh pr create` and `gh pr edit` with backticks inside a single-quoted title, when the PR text has the approval stamp of the writing reviewer. A backtick outside quotes or inside double quotes still blocks the command.
- Requirements: R19 of the [spec](../specs/plugin-skeleton-and-setup.md).
- Files: `hooks/review_guard.py`, `hooks/test_review_guard.py`.
- Proof: Run `python3 -m unittest discover -s hooks` with tests for a single-quoted title, a double-quoted title, and a backtick outside quotes. Review the CI results on the PR.
- Depends on: None.

### Task 2: Move the plugin files into `plugin/`

- Result: The skills, subagents, hooks, scripts, review roles, and conventions are under `plugin/`, and this repository runs them there. The review script reads each role file next to itself, from the default branch while the role folder is inside the repository under review. The ADR, intent, spec, and plan conventions allow an edit of a link to a moved file. The links of the accepted artifacts point to the moved files.
- Requirements: R6, R8, and R9 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Plugin layout and This repository parts.
- Files: `plugin/skills/` (moved from `skills/`), `plugin/agents/` (moved from `agents/`), `plugin/hooks/` (moved from `hooks/`), `plugin/scripts/` (moved from `scripts/`), `plugin/reviewers/` (moved from `reviewers/`), `plugin/conventions/` (moved from `docs/conventions/`), `.claude/skills/`, `.claude/agents/`, `.claude/settings.json`, `.github/workflows/ci.yml`, `.github/workflows/protected-checks.yml`, `.github/pull_request_template.md`, `.gitattributes`, `.wongchon/config.json`, `AGENTS.md`, `README.md`, `docs/adrs/`, `docs/intents/`, `docs/specs/`, `docs/plans/`.
- Proof: Run the Checks of `AGENTS.md` with the paths under `plugin/`. Run `python3 -m unittest discover -s plugin/scripts` with a test of the role folder inside and outside the repository under review. Check with `git grep` that no link points to an old path. Review the CI results on the PR.
- Depends on: task 1.

### Task 3: Add the plugin manifest, the marketplace, and the hook configuration

- Result: `plugin/.claude-plugin/plugin.json` describes `wongchon` with a dependency on `ponytail`, and `.claude-plugin/marketplace.json` lists `wongchon` and `ponytail` at a pinned commit. `plugin/hooks/hooks.json` runs both guards in a project, and the messages of the review guard name the path of the review script in the plugin.
- Requirements: R1 and R5 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Manifest and marketplace part.
- Files: `plugin/.claude-plugin/plugin.json` (new), `.claude-plugin/marketplace.json` (new), `plugin/hooks/hooks.json` (new), `plugin/hooks/review_guard.py`, `plugin/hooks/test_review_guard.py`.
- Proof: Run `claude plugin validate .` and `claude plugin validate plugin`. Run `python3 -m unittest discover -s plugin/hooks`. Review the CI results on the PR.
- Depends on: task 2.

### Task 4: Add the plugin check of links and standard library imports

- Result: The plugin check `plugin/scripts/check_plugin.py` fails on a relative link under `plugin/` whose target is missing or outside `plugin/`, and on an import outside the standard library and `plugin/`. It also fails on a link in `.claude/` or a hook command that does not point under `plugin/`. The Checks of `AGENTS.md` run it.
- Requirements: R7 and R12 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Repository checks part.
- Files: `plugin/scripts/check_plugin.py` (new), `plugin/scripts/test_check_plugin.py` (new), `AGENTS.md`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts` with a test for each case. Run `python3 plugin/scripts/check_plugin.py` on this repository. Review the CI results on the PR.
- Depends on: task 2.

### Task 5: Keep 1 license file for each source and check the records

- Result: `plugin/licenses/` holds 1 license file for each third-party source, and no skill or review role keeps its own copy. The plugin check fails on a record without its license file, a license file without a record, and a `LICENSE` file under `skills/` or `reviewers/`.
- Requirements: R13 of the [spec](../specs/plugin-skeleton-and-setup.md), without the skill names, and the License files part.
- Files: `plugin/licenses/` (new), `plugin/skills/*/LICENSE` (removed), `plugin/reviewers/code-reviewer.LICENSE` (removed), `plugin/skills/THIRD_PARTY.md`, `plugin/reviewers/THIRD_PARTY.md`, `plugin/scripts/check_plugin.py`, `plugin/scripts/test_check_plugin.py`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts` with a test for each case. Run `python3 plugin/scripts/check_plugin.py` on this repository. Review the CI results on the PR.
- Depends on: task 4.

### Task 6: Check that each skill has a record or the name of a stage

- Result: The plugin check fails on a skill folder that has no record in `THIRD_PARTY.md` and whose name is not a stage name, `plan`, or `setup`.
- Requirements: R13 of the [spec](../specs/plugin-skeleton-and-setup.md), for the skill names.
- Files: `plugin/scripts/check_plugin.py`, `plugin/scripts/test_check_plugin.py`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts` with a test of a skill folder without a record. Review the CI results on the PR.
- Depends on: task 5.

### Task 7: Run `claude plugin validate` and the plugin check in CI

- Result: The protected `Plugin` job runs `claude plugin validate` on the root and on `plugin/`, and `plugin/scripts/check_plugin.py`, on each PR to `main`. `Check changes` protects the name of the job.
- Requirements: R14 of the [spec](../specs/plugin-skeleton-and-setup.md), and the `Plugin` row of the Repository checks part.
- Files: `.github/workflows/protected-checks.yml`, `plugin/scripts/check_changes.py`, `plugin/scripts/test_check_changes.py`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts`. After the merge, check that the `Plugin` job passes on the next PR, and that it fails on a draft PR with a broken `plugin.json`. The agent closes that PR after the check. Review the CI results on the PR.
- Depends on: task 3 and task 6.

### Task 8: Add the check of new code comments

- Result: `plugin/scripts/check_comments.py` fails on a new comment in a code file that is not an allowed directive, and on `TODO`, `FIXME`, `HACK`, and `shortcut:` in a comment. The Checks of `AGENTS.md` run it.
- Requirements: R10 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Code comments check part.
- Files: `plugin/scripts/check_comments.py` (new), `plugin/scripts/test_check_comments.py` (new), `AGENTS.md`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts` with a test for each comment marker, each allowed directive, and a marker inside a string. Run `python3 plugin/scripts/check_comments.py origin/main` on the branch. Review the CI results on the PR.
- Depends on: task 4.

### Task 9: Run the project checks in a reusable workflow

- Result: `.github/workflows/project-checks.yml` runs the `PR metadata`, `Stage gate`, and `Code comments` jobs for a caller at a pinned commit. The protected checks of this repository call it from the job `Project checks`, and `Check changes` protects its job names.
- Requirements: R9 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Project checks workflow part.
- Files: `.github/workflows/project-checks.yml` (new), `.github/workflows/protected-checks.yml`, `plugin/scripts/check_changes.py`, `plugin/scripts/test_check_changes.py`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts`. After the merge, check that `Project checks / PR metadata`, `Project checks / Stage gate`, and `Project checks / Code comments` run on the next PR with the same results as before. Review the CI results on the PR.
- Owner action: After the merge, change 2 required checks in the ruleset of `main`: `PR metadata` becomes `Project checks / PR metadata`, and `Stage gate` becomes `Project checks / Stage gate`. The agent gives the steps.
- Depends on: task 7 and task 8.

### Task 10: Add the `/wongchon:setup` skill

- Result: `/wongchon:setup` asks for the commit scopes, the language, a paragraph about the project, and the GitHub Project. It then opens 1 PR with the files of the Setup skill part, and creates the labels of the project.
- Requirements: R2 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Setup skill part.
- Files: `plugin/skills/setup/` (new).
- Proof: Run `python3 plugin/scripts/check_plugin.py`. Check that each template of the skill matches the file of this repository that it copies. Review the CI results on the PR.
- Depends on: task 2.

### Task 11: Check prose with Vale in CI

- Result: The protected `Prose` job runs Vale on each changed Markdown file. It uses a pinned version of Vale with a checked SHA-256, the style `Wongchon` from the English prose conventions, and the words of the `humanizer` skill.
- Requirements: R11 of the [spec](../specs/plugin-skeleton-and-setup.md), and the `Prose` row of the Repository checks part.
- Files: `.vale.ini` (new), `.vale/styles/Wongchon/` (new), `.github/workflows/protected-checks.yml`, `plugin/scripts/check_changes.py`, `plugin/scripts/test_check_changes.py`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts`. After the merge, check that the `Prose` job passes on the next PR, and that it fails on a draft PR with a test file that breaks the style. The agent closes that PR after the check. Review the CI results on the PR.
- Depends on: task 9.

### Task 12: Check Markdown with markdownlint in CI

- Result: The protected `Markdown` job runs `markdownlint-cli2` through its action at a pinned commit on each changed Markdown file, with a configuration that follows the Markdown conventions.
- Requirements: R11 of the [spec](../specs/plugin-skeleton-and-setup.md), and the `Markdown` row of the Repository checks part.
- Files: `.markdownlint-cli2.jsonc` (new), `.github/workflows/protected-checks.yml`, `plugin/scripts/check_changes.py`, `plugin/scripts/test_check_changes.py`.
- Proof: Run `python3 -m unittest discover -s plugin/scripts`. After the merge, check that the `Markdown` job passes on the next PR, and that it fails on a draft PR with a test file that breaks the configuration. The agent closes that PR after the check. Review the CI results on the PR.
- Depends on: task 11.

### Task 13: Copy the debugging, simplification, Git, and frontend skills

- Result: `plugin/skills/` has `debugging-and-error-recovery`, `code-simplification`, `git-workflow-and-versioning`, and `frontend-ui-engineering` from agent-skills 0.6.17, rewritten as the Copied skills part states, each with its record.
- Requirements: R16 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Copied skills part.
- Files: `plugin/skills/debugging-and-error-recovery/` (new), `plugin/skills/code-simplification/` (new), `plugin/skills/git-workflow-and-versioning/` (new), `plugin/skills/frontend-ui-engineering/` (new), `plugin/skills/THIRD_PARTY.md`.
- Proof: Run `python3 plugin/scripts/check_plugin.py`. Review the CI results on the PR.
- Depends on: task 5.

### Task 14: Add the paths of the stage scopes to `.wongchon/config.json`

- Result: Each stage scope in `commit.scopes` of `.wongchon/config.json` lists the paths of its files. The `plugin` scope covers the manifests, the licenses, and the setup skill, as the Commit scopes part states.
- Requirements: R18 of the [spec](../specs/plugin-skeleton-and-setup.md), and the Commit scopes part.
- Files: `.wongchon/config.json`.
- Proof: Run `python3 -m json.tool .wongchon/config.json > /dev/null`. Check each path against the Commit scopes part. Review the CI results on the PR.
- Depends on: task 2.

### Task 15: Add the architecture convention

- Result: `plugin/conventions/architecture.md` defines `ARCHITECTURE.md` with the sections Parts, Connections, Reasons, and Rules, and a Check column for each rule. `AGENTS.md` links the convention, and the artifact reviewer reviews `ARCHITECTURE.md`.
- Requirements: The Architecture convention part of the [spec](../specs/plugin-skeleton-and-setup.md).
- Files: `plugin/conventions/architecture.md` (new), `plugin/reviewers/artifact-reviewer.md`, `AGENTS.md`.
- Proof: Run `python3 plugin/scripts/check_plugin.py`. Review the CI results on the PR.
- Depends on: task 8.

### Task 16: Write `ARCHITECTURE.md` of this repository

- Result: `ARCHITECTURE.md` states the parts of the plugin, how they connect, the reasons, and the rules from the specs, and each rule names its check.
- Requirements: R17 of the [spec](../specs/plugin-skeleton-and-setup.md).
- Files: `ARCHITECTURE.md` (new).
- Proof: Run `python3 plugin/scripts/review.py artifact-reviewer` on the change. Review the CI results on the PR.
- Depends on: None.

### Task 17: Check the plugin in a TypeScript repository

- Result: The plugin installs from the marketplace of this repository in a new TypeScript repository, with `ponytail`, and `/wongchon:setup` opens its PR there. On the next PR in that repository, the project checks run and pass, the stage skills read their conventions, and each guard blocks the commands that it blocks in this repository.
- Requirements: R1, R2, R3, R4, and R5 of the [spec](../specs/plugin-skeleton-and-setup.md).
- Files: None.
- Proof: The maintainer adds the marketplace and installs `wongchon`. Claude Code installs `ponytail` with it. `/wongchon:setup` opens 1 PR and creates the labels. On the first PR after the PR of the setup merges, the 3 project checks pass. Each stage skill opens the conventions that it links, and each guard blocks a command that it blocks in this repository.
- Owner action: Create the TypeScript repository, install the plugin, run `/wongchon:setup`, merge its PR, and open 1 small PR, with the steps that the agent gives.
- Depends on: None.

### Task 18: Record the end of `plugin-skeleton-and-setup` in the roadmap

- Result: The phase 5 row of `ROADMAP.md` shows `Done` with the links to the PRs of both changes of the phase, and the ruleset of `main` requires each new check.
- Requirements: R15 of the [spec](../specs/plugin-skeleton-and-setup.md).
- Files: `ROADMAP.md`.
- Proof: Check the phase 5 row and the open questions of `ROADMAP.md`. The maintainer checks the required checks of the ruleset. Review the CI results on the PR.
- Owner action: Add `Plugin`, `Prose`, `Markdown`, and `Project checks / Code comments` to the required checks of the ruleset of `main`, with the steps that the agent gives.
- Depends on: None.

## Checkpoints

- After task 2: Each stage skill, hook, review role, and check of this repository runs from `plugin/`, and each test passes.
- After task 9: The maintainer changed the required checks of the ruleset to the new check names, so the next PR can merge.
- After task 10: The maintainer can install the plugin from `main` for task 17.

## Risks

| Risk | Mitigation |
| --- | --- |
| The review script of task 2 reads the role files from `plugin/reviewers/` on `main`, but that folder does not exist until task 2 merges. | Task 2 runs its review roles with the review script of `main`, from a separate worktree of `main`. |
| The hooks of a running session use the old paths of `hooks/` after task 2 moves them, and a missing hook file blocks each command. | Task 2 is built in its own worktree, and the session restarts after the merge. |
| The protected jobs run from `main`, so a new job runs only on the PRs after its task merges. | Tasks 7, 9, 11, and 12 prove their jobs on the next PR and on a draft PR that breaks the check. |
| `claude plugin validate` can need a login in CI. | Task 7 proves it. Otherwise the job checks the manifests with the standard library, and a follow-up Issue tracks the validation, as the spec states. |
| `pull_request_target` can fail with a reusable workflow. | Task 9 proves it on the next PR, and the full workflow is the fallback, as ADR-0050 states. |
| The setup skill can fail to find the commit of the installed plugin. | Task 17 proves it before task 18. A failure adds a task, as the Changes rules of the plan conventions state. |
