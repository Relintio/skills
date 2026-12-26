---
name: relintio-cli
description: Operate the Relintio CLI commands npx relintio@latest init, verify and doctor. Use when installing Relintio from the command line, scripting a license check in CI or a deploy pipeline, diagnosing a project without changing files, or interpreting the CLI's exit codes and flags. Covers runtime detection, package-manager selection, .env handling, automatic Express wiring, and the dry-run.
license: MIT
metadata:
  version: "1.3.0"
  package: relintio
---

# The Relintio CLI

```bash
npx relintio@latest init
```

One pass: detect the runtime, install the agent SDK with the project's own package manager, write `UP_LICENSE_KEY` and `UP_API_URL`, add `.env` to `.gitignore`, register the Express middleware when it can do so safely, and verify the licence against the control plane.

Zero runtime dependencies, Node 18+. Node is needed on the machine that runs the command, not in the project: the project itself can be any of the twenty-one supported runtimes.

## Commands

### `init`

Safe to run more than once. An agent already in the manifest is neither reinstalled nor declared a second time, an entry file already wired is left alone, and existing `.env` values are updated in place rather than appended.

```bash
npx relintio@latest init
UP_LICENSE_KEY=UP_LIVE_… npx relintio@latest init --domain shop.example.com --yes
npx relintio@latest init --dry-run
```

Reach for `--dry-run` first on any repository you did not write. It prints the plan (install command, env changes, which file would be edited) and changes nothing.

### How to pass the key

`init` takes the key from `--license-key`, then `UP_LICENSE_KEY` in the environment, then `.env`. Use the environment variable.

`--license-key` puts a secret in argv, which lands in shell history, is readable in the process list by anything running as that user, and is written out verbatim wherever the command is recorded. If an agent runs the command, that record is its own transcript, which is the same thing as pasting the key into a prompt. A person typing at their own terminal, or copying the prepared command out of Dashboard → Deployment, is making a different trade and may use the flag.

When the key is in neither the environment nor `.env`, ask the user to export it or to run the command themselves. Do not ask for it in the conversation, and do not echo it back. Every place the CLI prints the key it is masked, including under `--json`, and it is written only to `.env`, which the same run adds to `.gitignore`.

### `verify`

Ask the control plane whether this licence is currently active. Reads the key from the same three places as `init`, in the same order.

```bash
npx relintio@latest verify
npx relintio@latest verify --json
```

Exits `0` when active and `1` when not, so it drops straight into a deploy pipeline as a gate.

"Active" means the licence resolves, the subscription is live, the control plane
is willing to talk to this agent version, and the domain is receiving a policy.
The last of those is the one worth naming: a licence can be perfectly healthy
while the domain is over the plan's site allowance or has been unlinked, in
which case the site is not protected at all. That answer arrives as an HTTP 200
and is reported as a failure, with the reason.

A monthly event allowance at or over its threshold is reported as a warning and
does not affect the exit code. Going over an allowance withdraws no protection;
it is a billing conversation, and it must not fail a deployment.

### `doctor`

Read-only. Reports everything that would stop this project being protected without touching a file, so it is safe in CI and safe on a repository you are unfamiliar with.

```bash
npx relintio@latest doctor
npx relintio@latest doctor --offline --json
```

Checks the runtime, whether the SDK is actually a declared dependency, whether the key and API URL are set, whether the key matches the expected shape, whether `.env` is git-ignored, whether a domain can be inferred, and whether the control plane agrees the licence is active and is sending this domain a policy. It reports the monthly event allowance when the answer carries one, as a warning rather than a failure.

## Options

| Option | Meaning |
| --- | --- |
| `-k, --license-key <key>` | Falls back to `UP_LICENSE_KEY`, then `.env`. |
| `-d, --domain <host>` | Inferred from `APP_URL` or `homepage` when omitted. Hostname only. |
| `-r, --runtime <id>` | Skip detection. Honoured by `init` and `doctor`. `vercel`, `supabase`, `firebase`, `wordpress`, `shopify`, `nuxt`, `svelte`, `angular`, `expo`, `vue`, `express`, `node`, `react`, `python`, `php`, `go`, `ruby`, `rust`, `java`, `dotnet`, `zig`. |
| `--api-url <url>` | Defaults to `https://api.relintio.com/v1`. |
| `--cwd <dir>` | Project root. |
| `-y, --yes` | Accept every prompt. Implied when stdin is not a TTY, so CI never hangs. |
| `--dry-run` | Print the plan, change nothing. |
| `--no-install` | Skip the package install. |
| `--no-wire` | Never touch application source. |
| `--no-verify` | Skip the network check. |
| `--offline` | `doctor` only: skip the control-plane call. |
| `--json` | Machine-readable output for `verify` and `doctor`. |
| `-h, --help` | Print the command list and every option. |
| `-v, --version` | Print the CLI version. |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Done. |
| `1` | Could not proceed: bad arguments, no runtime detected, failed install, or `verify`/`doctor` found a problem. |
| `2` | `init` only: everything is in place but verification failed. The install is not the problem; the license or the network is. |

That `2` matters in a pipeline. Treating it as a hard failure will roll back a perfectly good install because a subscription lapsed.

## Which runtimes it can finish

`init` completes the install unattended for nineteen of the twenty-one runtimes:

**Node.js, React, Express, Nuxt, Vue, Svelte, Angular, Vercel, Firebase, Expo, Supabase, Python, PHP, Go, Ruby, Rust, Java, .NET and Zig.**

Two need a person, and `init` names the step rather than pretending. **WordPress** activates `relintio-agent.zip` with `wp`, but the zip is generated for the licence, so it has to be downloaded from Dashboard → Deployment and saved in the project root first; without it `init` says exactly that and touches nothing else. **Shopify** is an app install rather than a package, so nothing goes into the repository and no `.env` is written; `init` names the dashboard steps and still verifies the licence, so an expired one surfaces now rather than later.

Installing and declaring are separate acts and `init` does both. Where the package manager declares as it installs, it is used: `npm`, `yarn`, `pnpm` or `bun` for every npm-published agent, `expo install` for Expo, `deno add` for the Supabase functions import map, then `composer require`, `go get`, `bundle add`, `cargo add`, `dotnet add package`, `zig fetch --save`, and Poetry, uv or pipenv on Python where the project uses one. Where nothing does, the manifest is edited directly: the requirement is appended to `requirements.txt` or added to the `[project] dependencies` array of a PEP 621 `pyproject.toml`, and Java's coordinate is written into the pom's `<dependencies>` or the Gradle `dependencies` block. Indentation, ordering, quote style and comments are preserved.

Some shapes are refused rather than guessed at, and `init` prints the one line to add: a repository holding both a pom and a Gradle build, a `pyproject.toml` whose dependencies are `dynamic`, a Python project that declares everything in `setup.py`, a Firebase project with no `functions/package.json`. Place that line yourself. Re-running `init` will not change the answer.

Syncing the environment is the developer's, not the CLI's. After a Python or Java manifest edit `init` prints `pip install -r requirements.txt` or `mvn dependency:resolve` rather than running it, because resolving into whichever interpreter is first on the PATH is how the dependency came to be installed somewhere nobody deploys from.

One outcome still looks like a failure and is not. Outside Express the CLI prints the registration snippet instead of writing it, so the app is configured and the dependency declared but not protected until that snippet is placed. Use the matching `relintio-<runtime>` skill to place it.

## What it decides, and how

**Runtime detection is ordered, not first-match-by-luck.** WordPress beats the `composer.json` beside it, Shopify beats its `package.json`, and React beats Node. When more than one still matches (a monorepo, a polyglot service), it says so and asks for `--runtime` rather than guessing.

**The package manager comes from the lockfile**, for every npm-published agent and not only for Node and React. `pnpm-lock.yaml` gets `pnpm add`, `bun.lockb` gets `bun add`, `yarn.lock` gets `yarn add`, `poetry.lock` or `[tool.poetry]` gets `poetry add`, `uv.lock` gets `uv add`, a `Pipfile` gets `pipenv install`. It does not impose npm on a pnpm project.

**The manifest `doctor` reads is the manifest `init` writes.** That is one rule with one purpose: the two commands cannot report different things about the same directory. If `init` reports success, `doctor` immediately afterwards is clean.

**`.env` edits are surgical.** An existing `UP_LICENSE_KEY` is rewritten where the author put it, so ordering and comments survive. New keys are appended under a labelled block. Values containing spaces or quotes are quoted.

**Source is only edited when the shape is unambiguous.** Express, and only when the app is a plain `const app = express()`. It matches the variable name the project actually uses, puts the import with the other imports rather than above a shebang, and registers before every other `app.use`. Anything less obvious is left alone and the snippet is printed instead. Running twice is a no-op.

## In CI

```yaml
- run: npx relintio@latest doctor --json
- run: npx relintio@latest verify --domain ${{ vars.APP_DOMAIN }}
  env:
    UP_LICENSE_KEY: ${{ secrets.UP_LICENSE_KEY }}
```

The key comes from the secret store through the environment, never from a file in the repository and never as an argument. `--yes` is implied without a TTY, so nothing hangs waiting for input.

## When not to use it

The CLI installs an agent. It does not tune policy. For thresholds, exclusions and the enforcement rollout, see `relintio-policy`. It also cannot fix a project whose entry point it declines to edit; when it prints a snippet instead of wiring, place that snippet yourself using the matching `relintio-<runtime>` skill. When there is no Node on the machine at all, when the project is WordPress or Shopify, or when the manifest is a shape it refuses to edit, use the licence-bound package from Dashboard → Deployment instead.
