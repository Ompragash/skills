# Coding agent skills

[Harness Preflight](skills/harness-preflight/SKILL.md) helps a coding agent choose and run the repository's own checks before commit. If a matching Harness pipeline is available, the agent can use the CLI or MCP to learn how CI verifies the code. The local workflow also works from repository evidence alone.

## Try it in Codex

Fork PyPA's `packaging` project, clone your fork, and introduce a small package-name normalization bug. The exercise starts from a revision with 79 passing tests in the affected file. Plan to use a terminal with Git, Python 3.11 or newer, an authenticated GitHub CLI (`gh auth login`), and a signed-in Codex CLI.

### 1. Fork the demo repo and clone it locally

Run these commands in a new terminal on macOS or Linux. Keep the terminal open for the remaining steps.

```sh
session_dir="$(mktemp -d)"
cd "$session_dir"
gh repo fork pypa/packaging --clone
cd packaging
git switch -c local-preflight-demo 1eb66ee0a5259a2f6ffb23735bf9a6757abc1e7b
```

### 2. Install the skill and check the baseline

```sh
git clone --depth 1 https://github.com/Ompragash/skills.git "$session_dir/skills"
mkdir -p .agents/skills
cp -R "$session_dir/skills/skills/harness-preflight" .agents/skills/
mkdir -p .git/info
echo '/.agents/skills/harness-preflight/' >> .git/info/exclude

python3 -m venv "$session_dir/venv"
. "$session_dir/venv/bin/activate"
python -m pip install pytest
PYTHONPATH=src python -m pytest -q tests/test_utils.py
```

Expect **79 passed**. Using `PYTHONPATH=src` makes pytest exercise this checkout. The skill installation stays local to your clone.

### 3. Introduce a failing change and start Codex

```sh
python - <<'PY'
from pathlib import Path
path = Path("src/packaging/utils.py")
source = path.read_text()
original = 'value = name.lower().replace("_", "-")'
assert source.count(original) == 1, "Check the demo revision and working tree"
path.write_text(source.replace(original, 'value = name.replace("_", "-")'))
PY
codex
```

Paste this into the new Codex session:

> Preflight my changes. Show me one actionable failure, fix the cause while preserving the tests, and rerun the same check. Tell me which snapshot passed and what still needs CI. Keep this demo local.

You can also invoke the skill explicitly with `$harness-preflight`.

**What to look for.** The changed function preserves uppercase letters where callers expect lowercase. The agent should show a concrete failing case, repair the function, and show the same test passing. The exact count depends on its test selector. When it runs the whole affected file, the seeded change produces five failures and 74 passes, followed by 79 passes after the repair.

## Use it on your own repository

Copy the same skill folder into `.agents/skills/` in your checkout and start a fresh Codex session. The agent can select tests for any language where the repo exposes the relevant commands and the toolchain is available. If you want it to consult an existing PR pipeline, include the pipeline URL in your request. Try “Preflight my changes against this Harness PR pipeline” with its URL, or “Fix it and preflight again” after a failure. Ask for a commit, push, or hosted run when you are ready for that step.

If you installed the earlier `harness-local-checks` skill, replace that project-local installation with `harness-preflight` and start a fresh agent session.
