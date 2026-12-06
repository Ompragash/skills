# Read CI context for a local check

Use the route requested by the developer. Otherwise use an available, authenticated connection that matches the requested account. Check the project and repository binding before taking a pipeline's commands as evidence. If there are multiple plausible pipelines and the checkout cannot distinguish them, use the repo's local checks and report the ambiguity.

## Harness MCP

Select the connection for the intended account. Read the supplied pipeline URL with the exposed get operation. If you have a project URL, list pipelines within that project and fetch the matching pipeline by identifier. For the generic Harness MCP, use `harness_list(resource_type="pipeline", url=project_url)` and `harness_get(resource_type="pipeline", resource_id=pipeline_id, org_id=org_id, project_id=project_id)`. Inspect the tool description for a different server version. Match the configured codebase, package path and CI step to repository evidence. Quote only the relevant check, its location and any required runtime.

## Harness CLI

Inspect the installed CLI's help and resolved authentication scope. On the verb-first CLI, use `harness auth status`, then `harness get pipeline --help` to confirm the syntax. With the correct account profile selected, substitute the verified identifiers:

```sh
harness list pipeline --org "$org_id" --project "$project_id"
harness get pipeline "$pipeline_id" --org "$org_id" --project "$project_id" --format yaml
```

If CLI setup is requested and the executable is missing, use the official platform installer. For automated Unix installation the installer supports `--core --non-interactive --install-dir <directory>`. Verify the installed binary with `harness --version`. If credentials are already supplied via `HARNESS_API_KEY`, let the CLI resolve them and pass the org and project explicitly. For saved credentials, select the matching profile with `--profile` on each command. If interactive SSO is required, use `harness auth login --sso --profile <name> --org <org> --project <project>` and resume after browser sign-in. Keep secret values out of shell arguments, logs, and chat. With neither authenticated route available, continue with repository evidence and record the missing context. [Official CLI installation and authentication](https://github.com/harness/cli)

## Interpreting a pipeline

Extract the local equivalent of its verification step. Resolve working directory, workspace filter, interpreter, configuration and required services. For example, a step that changes to a package directory before running its test script needs the same directory locally. Harness expressions, CI-provided secrets, image-only tools, hosted services and platform matrices may limit equivalence. Name the specific gap and report the locally verified subset. Use local shell output for this working tree's result.
