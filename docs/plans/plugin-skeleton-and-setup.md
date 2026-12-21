# Plan: plugin skeleton and setup

Author: Vasapol Rittideah

Status: `Approved`

Spec: [`docs/specs/plugin-skeleton-and-setup.md`](../specs/plugin-skeleton-and-setup.md)

## Tasks

Tasks are tracked in the [wongchon](https://github.com/users/vasapolrittideah/projects/5) GitHub Project under the [`plugin-skeleton-and-setup`](https://github.com/vasapolrittideah/wongchon/milestone/4) milestone. Each task is 1 PR, in this order, except task 17, which checks the plugin in another repository and has no PR. Each Issue states its result, requirements, files, proof, owner action, and the Issues that block it.

1. [#100 Allow backticks in quoted PR titles in the review guard](https://github.com/vasapolrittideah/wongchon/issues/100)
2. [#108 Move the plugin files into `plugin/`](https://github.com/vasapolrittideah/wongchon/issues/108)
3. [#109 Add the plugin manifest, the marketplace, and the hook configuration](https://github.com/vasapolrittideah/wongchon/issues/109)
4. [#90 Add the plugin check of links and standard library imports](https://github.com/vasapolrittideah/wongchon/issues/90)
5. [#91 Keep 1 license file for each source and check the records](https://github.com/vasapolrittideah/wongchon/issues/91)
6. [#92 Check that each skill has a record or the name of a stage](https://github.com/vasapolrittideah/wongchon/issues/92)
7. [#88 Run `claude plugin validate` and the plugin check in CI](https://github.com/vasapolrittideah/wongchon/issues/88)
8. [#110 Add the check of new code comments](https://github.com/vasapolrittideah/wongchon/issues/110)
9. [#111 Run the project checks in a reusable workflow](https://github.com/vasapolrittideah/wongchon/issues/111)
10. [#112 Add the `/wongchon:setup` skill](https://github.com/vasapolrittideah/wongchon/issues/112)
11. [#113 Check prose with Vale in CI](https://github.com/vasapolrittideah/wongchon/issues/113)
12. [#114 Check Markdown with markdownlint in CI](https://github.com/vasapolrittideah/wongchon/issues/114)
13. [#115 Copy the debugging, simplification, Git, and frontend skills](https://github.com/vasapolrittideah/wongchon/issues/115)
14. [#80 Add the paths of the stage scopes to `.wongchon/config.json`](https://github.com/vasapolrittideah/wongchon/issues/80)
15. [#116 Add the architecture convention](https://github.com/vasapolrittideah/wongchon/issues/116)
16. [#117 Write `ARCHITECTURE.md` of this repository](https://github.com/vasapolrittideah/wongchon/issues/117)
17. [#118 Check the plugin in a TypeScript repository](https://github.com/vasapolrittideah/wongchon/issues/118)
18. [#119 Record the end of `plugin-skeleton-and-setup` in the roadmap](https://github.com/vasapolrittideah/wongchon/issues/119)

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
