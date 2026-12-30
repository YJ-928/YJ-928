# Open-source contributions

A record of my work on open-source projects. Maintainer of [zigflow/zigflow](https://github.com/zigflow/zigflow) since October 2026.

Generated daily by [oss-contributions-ledger](https://github.com/YJ-928/oss-contributions-ledger).

**17 merged pull requests** across **3 repositories**, and **6 issues** reported. Took part in **10 discussions**. Reviewed **4 pull requests**.

## [zigflow/zigflow](https://github.com/zigflow/zigflow)

### Pull requests

| PR | Status | Title | Fixes |
|---|---|---|---|
| [#684](https://github.com/zigflow/zigflow/pull/684) | Open | fix(deps): bump golang.org/x/net to v0.64.0 for CVE-2026-97044 |  |
| [#682](https://github.com/zigflow/zigflow/pull/682) | Merged 2026-12-24 | fix(e2e): use a RustFS secret of 8 characters | [#681](https://github.com/zigflow/zigflow/issues/681) |
| [#680](https://github.com/zigflow/zigflow/pull/680) | Merged 2026-12-24 | fix(cloudevents): don't build events when no client is enabled | [#679](https://github.com/zigflow/zigflow/issues/679) |
| [#657](https://github.com/zigflow/zigflow/pull/657) | Merged 2026-11-11 | ci: run the pr review job on ubuntu-24.04 |  |
| [#644](https://github.com/zigflow/zigflow/pull/644) | Merged 2026-11-09 | feat: add scheduleWorkflowType and deprecate scheduleWorkflowName | [#617](https://github.com/zigflow/zigflow/issues/617) |
| [#638](https://github.com/zigflow/zigflow/pull/638) | Merged 2026-10-23 | fix(tasks)!: set the error instance to a JSON Pointer to the task | [#629](https://github.com/zigflow/zigflow/issues/629) |
| [#637](https://github.com/zigflow/zigflow/pull/637) | Merged 2026-10-23 | fix(do): register every task list that runs as its own workflow | [#630](https://github.com/zigflow/zigflow/issues/630) |
| [#626](https://github.com/zigflow/zigflow/pull/626) | Merged 2026-10-12 | refactor!: remove the GetVersion gates for activity inputs and activity names |  |
| [#623](https://github.com/zigflow/zigflow/pull/623) | Merged 2026-10-11 | fix(deps): bump golang.org/x/net to v0.60.0 for CVE-2026-78669 |  |
| [#622](https://github.com/zigflow/zigflow/pull/622) | Merged 2026-10-11 | test: resolve the temp dir symlink in the working-directory test |  |
| [#615](https://github.com/zigflow/zigflow/pull/615) | Merged 2026-10-08 | fix: resolve activity inputs in the workflow before scheduling | [#462](https://github.com/zigflow/zigflow/issues/462) |
| [#609](https://github.com/zigflow/zigflow/pull/609) | Merged 2026-09-30 | fix(run): pass run.workflow.input to the child workflow | [#608](https://github.com/zigflow/zigflow/issues/608) |
| [#592](https://github.com/zigflow/zigflow/pull/592) | Merged 2026-09-22 | feat(validate): warn about nested do tasks mixed with executable tasks | [#585](https://github.com/zigflow/zigflow/issues/585) |
| [#591](https://github.com/zigflow/zigflow/pull/591) | Merged 2026-09-18 | fix(fork): wait for branches to be cancelled before the fork returns |  |
| [#586](https://github.com/zigflow/zigflow/pull/586) | Merged 2026-09-17 | fix(listen): report a listen timeout as the Zigflow timeout error |  |
| [#574](https://github.com/zigflow/zigflow/pull/574) | Merged 2026-09-10 | fix(http): encode the request body for the declared Content-Type |  |
| [#568](https://github.com/zigflow/zigflow/pull/568) | Merged 2026-09-08 | fix(utils): honour io.Writer contract in LogWriter.Write |  |

### Issues reported

| Issue | Opened | Title | Outcome |
|---|---|---|---|
| [#681](https://github.com/zigflow/zigflow/issues/681) | 2026-12-24 | e2e: RustFS 1.1.0 rejects the external storage test's secret | Completed 2026-12-24 |
| [#679](https://github.com/zigflow/zigflow/issues/679) | 2026-12-23 | CloudEvents are built for every task even when no client is configured | Completed 2026-12-24 |
| [#608](https://github.com/zigflow/zigflow/issues/608) | 2026-09-29 | run.workflow.input is ignored: the child workflow receives the parent's input | Completed 2026-09-30 |
| [#587](https://github.com/zigflow/zigflow/issues/587) | 2026-09-17 | Cancelling a workflow does not stop it: remaining tasks run and it completes | Completed 2026-09-17 |
| [#493](https://github.com/zigflow/zigflow/issues/493) | 2026-06-21 | DoTaskBuilder incorrectly drops sibling DoTask after ForTask causing "next target specified but not found" | Closed as not planned |

### Discussions

| Issue | Title | Status |
|---|---|---|
| [#655](https://github.com/zigflow/zigflow/issues/655) | Evaluate managed AI code review alternatives to the custom PR review workflow | Open |
| [#630](https://github.com/zigflow/zigflow/issues/630) | `fork` branch made only of `do` tasks never completes: `unable to find workflow type: workflow_fork_<task>_<branch>` | Completed 2026-10-23 |
| [#629](https://github.com/zigflow/zigflow/issues/629) | `raise` and `listen` timeout set the error `instance` to the workflow ID instead of a JSON Pointer to the task | Completed 2026-10-23 |
| [#627](https://github.com/zigflow/zigflow/issues/627) | Allow health check and prometheus ports to bind to a random port | Completed 2026-10-13 |
| [#617](https://github.com/zigflow/zigflow/issues/617) | Change scheduleWorkflowName metadata to scheduleWorkflowType | Completed 2026-11-09 |
| [#590](https://github.com/zigflow/zigflow/issues/590) | Update Homebrew cask to use postflight_steps | Completed 2026-10-23 |
| [#585](https://github.com/zigflow/zigflow/issues/585) | Validator should flag nested do workflow definitions in mixed task lists | Completed 2026-09-22 |
| [#525](https://github.com/zigflow/zigflow/issues/525) | `for` and `try` blocks compile to child workflows — fan-in read/lock amplification on hot parents at scale | Completed 2026-10-16 |
| [#491](https://github.com/zigflow/zigflow/issues/491) | Enforce `document.dsl` Version Validation | Open |
| [#462](https://github.com/zigflow/zigflow/issues/462) | Activity inputs should be expression-evaluated before scheduling activities | Completed 2026-10-08 |

### Reviews given

| PR | Author | Title | Status |
|---|---|---|---|
| [#647](https://github.com/zigflow/zigflow/pull/647) | [@jaisondavid-m](https://github.com/jaisondavid-m) | fix(tasks): prevent nil pointer dereference in raise task when title is omitted | Merged 2026-11-11 |
| [#624](https://github.com/zigflow/zigflow/pull/624) | [@ShlomitSibony](https://github.com/ShlomitSibony) | feat(tasks)!: run for and try bodies inline in the parent workflow | Merged 2026-10-16 |
| [#595](https://github.com/zigflow/zigflow/pull/595) | [@arthurepc](https://github.com/arthurepc) | feat(cli): add reusable workflow test runner with isolated queues | Open |

## [zigflow/schema](https://github.com/zigflow/schema)

### Pull requests

| PR | Status | Title | Fixes |
|---|---|---|---|
| [#22](https://github.com/zigflow/schema/pull/22) | Merged 2026-10-28 | feat: add scheduleWorkflowType and deprecate scheduleWorkflowName |  |

### Reviews given

| PR | Author | Title | Status |
|---|---|---|---|
| [#25](https://github.com/zigflow/schema/pull/25) | [@SGunner2014](https://github.com/SGunner2014) | feat: Add optional task queue prop to RunWorkflow | Merged 2026-11-03 |

## [temporalio/sdk-go](https://github.com/temporalio/sdk-go)

### Issues reported

| Issue | Opened | Title | Outcome |
|---|---|---|---|
| [#3044](https://github.com/temporalio/sdk-go/issues/3044) | 2026-12-24 | External Storage: side effect, local activity and memo payloads over the size limit fail with TMPRL1103 since v1.43.0 | Completed 2026-12-29 |
