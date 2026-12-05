# CodeLedger

## Quickstart

**Portable 0.10.88** provides focused repository lookup. Use it for read-only lookup through the CLI or MCP. It reads committed Git HEAD and cites the revision, file, and line.

Use Node.js 20 or newer, Git on your PATH, and a worktree with a commit.

```sh
npm install --global @codeledger/cli@0.10.88
codeledger --version
cd /path/to/worktree
codeledger activate --task "Where is the HTTP retry delay set?" --query "Retry-After" --source-only
```

Replace `Retry-After` with a symbol or phrase from your repo. [Connect your coding agent](#connect-your-coding-agent) or [tell us how your first lookup went](https://github.com/codeledgerECF/codeledger/issues/new?template=first-lookup.yml).

Use `--source-only` to retain source and tests while skipping Markdown and files under documentation and planning directories. The search is literal and returns up to 20 matches. To check a single file, add `--file src/retry.ts`. The result includes a `requested_context_missing` warning when the file is missing from committed HEAD. Use your client's file tools for uncommitted changes.

### Connect your coding agent

Configure a local stdio MCP server to run `codeledger-mcp` with `--repo /absolute/path/to/worktree`. Use the launcher’s absolute path if needed. On Windows you can also launch the installed `codeledger-open.cjs` with Node and pass `mcp start --repo` followed by the worktree path.

Choose a repository and ask your agent to find a symbol or phrase and cite the result. The `get_activation_payload` tool accepts `source_only: true` and includes `runtime_version` in its lookup results.

### Download for offline use

Get the [portable ZIP](https://github.com/codeledgerECF/codeledger/releases/download/v0.10.88/codeledger-0.10.88-portable.zip) and [checksums](https://github.com/codeledgerECF/codeledger/releases/download/v0.10.88/SHA256SUMS.txt). Verify the ZIP against the checksum, extract it, and use `node /path/to/codeledger-open.cjs` in place of `codeledger`.

## Full-runtime quickstart

Choose **0.10.86** if you use task context bundles, validation, or session evidence. It selects files and excerpts locally and records the repository revision.

Use Node.js 22 or newer, Git on your PATH, and a local worktree with a committed HEAD.

```sh
npm install --global @codeledger/cli@0.10.86
codeledger --version
cd /path/to/worktree
task='Preserve explicit zero when applying the default and add a regression test'
codeledger ready --task "$task"
codeledger activate --task "$task"
```

Replace the example with your own task. Have your agent read `.codeledger/active-bundle.md` before editing. Review any repository files created by onboarding before committing them.

After the work, run your project's actual validation command and review the result. This example uses an npm project's test script.

```sh
codeledger validate -- npm test
codeledger verify --task "$task" --json
codeledger session-summary --json
codeledger session brief --json
```

Validation records what ran and the revision and working tree it tested. Verification and the session recap expose the available evidence. Use the session brief to continue the work in another session.

### Connect an MCP client

Configure your client to launch the installed CLI over stdio. Use its absolute executable path if your client does not inherit your PATH.

```json
{
  "command": "codeledger",
  "args": ["mcp", "start", "--cwd", "/absolute/path/to/worktree", "--profile", "core"]
}
```

Call `get_activation_payload` after activation to inspect the current task and its freshness. With Team or Enterprise, call `get_active_context` with the task as `intent` to retrieve full selected context through MCP. Local CLI context selection and the activation diagnostic work without a paid license.

### Managed writes

Managed writes are opt-in. The qualified Linux Docker workflow uses an explicitly configured executor and signed authorization for file writes. A normal CLI install does not confine a coding agent's direct writes to the host checkout.

## Tested platforms

The exact v0.10.86 package passed clean-install, context-selection, MCP stdio, validation and continuity checks on Apple Silicon macOS, Linux x64 and Windows x64 with Node.js 22.22.2. Full licensed MCP context export was exercised on macOS. Signed managed-write enforcement was exercised on Linux Docker. The [portable 0.10.88 release](https://github.com/codeledgerECF/codeledger/releases/tag/v0.10.88) is available for read-only lookup.

## Uninstall

```sh
npm uninstall --global @codeledger/cli
```

Remove the CodeLedger MCP entry from your client. Repository-local CodeLedger configuration and evidence remain in your worktree. Review those files before removing them, especially if you need the receipts or session history.

## Feedback

[Open a developer feedback issue](https://github.com/codeledgerECF/codeledger/issues/new?title=CodeLedger%200.10.86%20feedback). Include your OS, Node and client versions, a public or sanitized example, and what you expected. [Report security issues privately](https://github.com/codeledgerECF/codeledger/security/advisories/new).

<details>
<summary>Archived full-runtime reference</summary>

# CodeLedger

**Give AI coding agents the right repo context before they start - then verify
what changed.**

CodeLedger is local-first context control for AI coding agents. It scans a
repository, selects a bounded task-relevant set of files, and writes an
evidence-backed context bundle before the agent begins work.

Works with Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, and other
CLI or MCP-compatible coding agents.

## Try It

```bash
npm install -g @codeledger/cli@0.10.86
cd your-project
codeledger ready --task "Fix null handling in user service"
```

CodeLedger initializes the repo if needed, refreshes the index, and creates the
task-specific bundle at `.codeledger/active-bundle.md`. Your agent reads that
artifact first so it starts with the files most relevant to the task.

Runtime analysis is local by default. Installing or updating may fetch packages
or release artifacts from npm and GitHub Releases; CodeLedger runtime analysis
does not send your source code through CodeLedger telemetry by default.

![CodeLedger task flow](docs/assets/codeledger-task-flow.svg)

## Example Benchmark

Example result from a mid-sized Node.js service. Results vary by repository,
task, agent, and scenario.

| Metric | Without CodeLedger | With CodeLedger | Change |
| ------ | ------------------ | --------------- | ------ |
| Tests Passed | 78% | 94% | +16% |
| Iterations | 4 | 2 | -50% |
| Files Changed | 17 | 9 | -47% |
| Time to Finish | 6m 12s | 3m 40s | -41% |
| Token Usage | 28k | 18k | -36% |

Do not take the benchmark on faith - measure CodeLedger on your own repo:

```bash
codeledger compare \
  --scenario .codeledger/harness/scenarios/auth-rate-limit.json \
  --guided
```

If CodeLedger improves your coding-agent workflow, star the repo to follow
releases and help other developers discover it.

## Start Here

- [Getting Started](GETTING-STARTED.md)
- [CLI Reference](docs/CLI_COMMAND_REFERENCE.md)
- [How It Works](docs/ARCHITECTURE_OVERVIEW.md)
- [MCP Server](docs/MCP.md)
- [Feature Tiers](docs/FEATURE_TIERS.md)
- [Security](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Latest Release](https://github.com/codeledgerECF/codeledger/releases/latest)
- [npm package](https://www.npmjs.com/package/@codeledger/cli)

## How It Works

1. CodeLedger scans the repo for deterministic local signals such as dependency
   structure, churn, tests, contracts, and task keywords.
2. It ranks and packs a bounded set of task-relevant files.
3. It writes `.codeledger/active-bundle.md` for your coding agent.
4. After work, verification, receipts, and session summaries help show what
   changed and whether the selected context was useful.

Same task plus same repo state produces the same file ranking behavior.

## Core Capabilities

- **Give agents the right context:** deterministic file selection, scope
  inference, bounded budgets, blast-radius hints, and co-change context.
- **Keep work continuous:** session summaries, checkpoints, mid-session refine,
  and handoff/recovery commands.
- **Keep agents inside the task:** scope contracts, intent governance, loop
  detection, and multi-agent conflict checks.
- **Prove what happened:** review intelligence, receipts, provenance, audit
  exports, and release evidence.

For the full command surface, see the [CLI Reference](docs/CLI_COMMAND_REFERENCE.md).

## Agent Integration

Claude Code can use CodeLedger hooks after `codeledger ready` initializes the
repo. Cursor, Codex, GitHub Copilot, Gemini CLI, Aider, Windsurf, and other
agents can read `CLAUDE.md` plus `.codeledger/active-bundle.md`, or use the
repo-local wrappers when available.

CodeLedger also includes an MCP server for supported tiers:

```bash
codeledger mcp start
codeledger mcp status
```

See [MCP Server](docs/MCP.md) and [Feature Tiers](docs/FEATURE_TIERS.md) for
setup and tier details.

## Trust And Verification

- Runtime source analysis runs locally by default.
- Source code is not sent through CodeLedger telemetry by default.
- No account is required for the local CLI flow.
- Public releases include `SHA256SUMS` and release-evidence artifacts.
- `codeledger doctor` checks the local install, hooks, config, index, and ledger
  health.
- The public wrapper, docs, harness, and scanning surface are inspectable in
  this repo; the protected hardened runtime is covered by `LICENSE-CORE`.

## Install

```bash
npm install -g @codeledger/cli@0.10.86
codeledger --version
```

You can also download `codeledger-cli-0.10.86.tgz` and its checksum from the [full-runtime 0.10.86 release](https://github.com/codeledgerECF/codeledger/releases/tag/v0.10.86). Verify the checksum, then install the file with `npm install -g ./codeledger-cli-0.10.86.tgz`.

## Everyday Flow

```bash
cd your-project
codeledger ready
codeledger ready --task "Fix null handling in user service"
```

Inside an initialized repo, you can also use:

```bash
codeledger activate --task "Fix null handling in user service"
codeledger doctor
```

Browser, cloud, and sandboxed environments can use the repo-local runtime
deployed under `.codeledger/bin/` after initialization or vendoring.

## Architecture

CodeLedger has an open public surface and a protected hardened runtime:

```text
PUBLIC:    CLI wrapper, types, repo scanner, harness, reports, docs, hooks
PROTECTED: Scoring engine, selection algorithm, confidence internals
```

Use `codeledger about`, `codeledger doctor`, and command-specific `--explain`
output to inspect behavior and evidence without exposing protected
implementation internals.

## Privacy

- Installation may use npm and GitHub Releases.
- Runtime analysis runs on your local machine by default.
- Runtime analysis makes zero source-code telemetry calls by default.
- Your source code is not required to leave your machine for the local CLI flow.
- Uninstall at any time.

## License

- Public wrapper, types, repo scanning, harness, reports, docs, and examples:
  [MIT](LICENSE)
- Downloaded hardened binary: [CodeLedger Core License](LICENSE-CORE)

GitHub may classify the combined licensing structure as "Other" because the
repo includes both MIT-covered public files and separately licensed protected
runtime terms. Changing the license files should be a human legal decision.

## Part Of ContextECF

CodeLedger applies Intelligent Context AI's context-control architecture to
software engineering. For enterprise-wide governed context across applications
and agents, see [ContextECF](docs/context-ecf.md).

CodeLedger is produced by Intelligent Context AI, Inc. See
[codeledger.dev](https://codeledger.dev).

</details>
