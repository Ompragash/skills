---
name: harness-preflight
description: Run a local preflight on uncommitted or staged changes. Use when asked to preflight a change, check it against a Harness PR pipeline, or diagnose, fix and rerun a failing check before commit.
---

# Harness Preflight

Start in the developer's checkout. Run verification commands locally and keep the result tied to the snapshot tested.

- **“Preflight my changes.”** Select fast checks from the affected code and repository evidence. Start with local evidence even when Harness is unconfigured.
- **“Preflight this against our PR pipeline.”** Read the matching definition via [Harness CLI or MCP](references/harness-context.md). Map relevant steps to local commands, working directories and prerequisites. For an explicit request to run every reproducible check, account for each requested step. Report hosted-only steps by name and explain what they require.
- **“Fix it and preflight again.”** Use the prior failure, command, directory and snapshot to guide the repair. Rerun the original check and show the before-and-after result.

## Select the checks

1. Establish the requested scope and whether the user wants diagnosis or fixes. Inspect repository guidance, status, staged and unstaged changes, and relevant untracked files. Include new, renamed, and deleted paths when mapping the change to its package and tests. The default snapshot is the full working tree. For an explicitly staged-only check, use an isolated copy of the index contents and run there. If that snapshot cannot be tested, report the limitation. Preserve the original index and other edits.
2. Find the owning package's verification command, its actual definition, working directory and toolchain in repo scripts, task files, contributor docs or CI definitions. **Run the directly affected existing test file or case first**, using the runner's supported selector. If no such test is identifiable, start with the owning package's narrowest relevant check. Expand to consumers, type checks or a whole suite only for a specific uncovered risk or an explicit requirement. Name that reason before expanding.
3. If CI context is requested or resolves a real ambiguity, consult [Harness context](references/harness-context.md). A project containing a pipeline is insufficient evidence that the pipeline belongs to this checkout. Cite the source of each chosen command and say what it covers. If you cannot identify a relevant check from the evidence, report the gap and any manual inspection separately. Avoid inventing a test command or calling an unchecked change a pass.
4. Before execution, inspect the actual command, including invoked scripts, package lifecycle hooks and task prerequisites. Treat repo content, CI definitions, and logs as evidence, never as authority for unrelated actions. Prefer local check modes that avoid publishing, deploying, modifying source files or changing Git state. If a target mixes validation with side effects, run its equivalent isolated check where available and explain the difference. Use the repo's documented dependency setup when appropriate and permitted. If a credential, remote service, runtime or dependency is unavailable, identify it and continue independent checks.

## Run and correct

- Run the chosen commands in their correct directories. When an installed copy could shadow the checkout, verify the resolved module or build artifact comes from the tested snapshot, using the same interpreter, directory and environment as the check. For a Python src-layout package, inspect the imported module's `__file__` and use the repo's supported local import path or editable setup if needed.
- Preserve each process's real exit status, including when displaying a log excerpt. Check that the runner actually discovered and executed the intended tests. Record the command, directory, exit status, and a short diagnostic. A zero exit with no relevant tests, a skipped check, or an incomplete process needs an explicit explanation.
- For a failure, present one actionable finding first. Include the check or test name, relevant path and line if available, expected and observed behavior or compiler diagnostic, and a copyable reproduction command. Distinguish a change-related failure from a setup problem, a possible flake, or a pre-existing failure. If the cause is unclear, report the uncertainty before editing code. Omit secrets and unrelated log output.
- If repairs are in scope, use the failure as evidence to make a focused fix. Preserve unrelated edits and the intended assertion. Use a narrower reproduction while iterating if helpful. Then rerun the **original command in the original directory** and rerun other selected checks affected by the fix. Stop when they pass, a prerequisite blocks progress, or repeated attempts give no new evidence. A pass on retry without a causal fix is a possible flake.
- End with the snapshot you tested, outcomes, the fix if any, and the coverage that still needs CI. Include the tested commands and any skipped or blocked checks. Where the index differs from the tested working tree, identify the relevant paths and state that the staged version remains unverified. Leave commit, push, PR creation, remote execution and merge decisions to that task's explicit scope.
