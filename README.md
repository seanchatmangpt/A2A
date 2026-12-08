# A2A (seanchatmangpt fork of the Agent2Agent protocol repository)

[![PyPI - Version](https://img.shields.io/pypi/v/a2a-sdk)](https://pypi.org/project/a2a-sdk)
[![Apache License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

<img src="docs/assets/a2a-logo-black.svg" alt="Agent2Agent Protocol Logo" width="100">

This repository is a fork of the upstream [a2aproject/A2A](https://github.com/a2aproject/A2A)
specification repository, pushed to `https://github.com/seanchatmangpt/A2A`. It keeps the upstream
protocol material (the proto file under `specification/`, the MkDocs site under `docs/`, the
governance and contribution documents) and adds a large Erlang/OTP implementation and several
integration components on top of it. The README at HEAD still describes only the upstream protocol;
this file restates both halves from the tree at HEAD.

The upstream protocol is an open standard for communication between opaque agentic applications:
agents discover each other through Agent Cards, exchange tasks and artifacts over JSON-RPC 2.0 on
HTTP(S), and collaborate without exposing internal state, memory, or tools (see
`docs/topics/what-is-a2a.md` and `docs/specification.md`).

## What is in the tree

| Path | What it is | Manifest or entry point |
|------|------------|-------------------------|
| `specification/` | Protocol Buffers source of the A2A spec plus `buf` config | `specification/a2a.proto` |
| `docs/`, `mkdocs.yml` | Protocol documentation site published at a2a-protocol.org | `requirements-docs.txt` |
| `erlang/a2a_erl/` | A2A server and YAWL workflow engine in Erlang/OTP (gen_statem tasks, SSE, push) | `rebar.config`, `src/a2a_erl.app.src` |
| `elrmcp_bridge/` | Bridge between elrmcp and Craftplan MCP servers (Erlang core, Python tooling) | `pyproject.toml`, `rebar.config`, `Makefile` |
| `craftplan/` | Craftplan MCP server and A2A agent with Docker Swarm deployment | `Makefile`, `deploy.sh` |
| `ggen/` | Generator for Erlang and cloud infrastructure code, driven by TTL ontologies | `ggen.toml`, `Makefile` |
| `config/` | Python configuration system for the Craftplan MCP + A2A + elrmcp integration | `config/pyproject.toml` |
| `security/` | Erlang auth and monitoring middleware modules | `security/*.erl` |
| `infrastructure/` | Helm chart for the Craftplan stack | `infrastructure/kubernetes/helm/craftplan/Chart.yaml` |
| `tests/` | Python test suite for the Craftplan MCP + A2A integration | `tests/pyproject.toml` |
| `generated/` | Four demo artifacts whose names match what `ggen/demo.erl` writes to `generated/` | `generated/demo_Dockerfile`, `generated/demo_helm/` |
| `adrs/` | Upstream architecture decision records | `adrs/adr-001-protojson-serialization.md` |

`FORWARD_DEPLOYMENT.md` at the root records how this repository is positioned inside the
maintainer's wider portfolio and states that it does not claim authorship of the upstream
specification.

The `generated/` provenance is inferred from names, not from a tracked build log: `ggen/demo.erl`
writes `generated/demo_a2a_task_store.erl`, `generated/demo_Dockerfile`, `generated/demo_deployment.yaml`,
and `generated/demo_helm/Chart.yaml` (relative paths, L228, L273, L337, L380), and the same four names
are the only entries under `generated/` at HEAD (`git ls-tree -r --name-only HEAD generated/`).

## Upstream protocol: getting started

- Documentation site: <https://a2a-protocol.org>
- Specification: <https://a2a-protocol.org/latest/specification/>
- Official SDKs live in separate repositories, not in this tree:
  - Python: <https://github.com/a2aproject/a2a-python> (`pip install a2a-sdk`)
  - Go: <https://github.com/a2aproject/a2a-go>
  - JavaScript: <https://github.com/a2aproject/a2a-js> (`npm install @a2a-js/sdk`)
  - Java: <https://github.com/a2aproject/a2a-java>
  - .NET: <https://github.com/a2aproject/a2a-dotnet> (`dotnet add package A2A`)
- Samples: <https://github.com/a2aproject/a2a-samples>

### Documentation site

From `docs/README.md`: install the docs dependencies with `pip install -r requirements-docs.txt`,
then run `mkdocs serve` and edit the Markdown files under `docs/` with live preview.

`scripts/build_docs.sh` regenerates the non-normative `specification/json/a2a.json` from the proto
file when it is stale, copies the spec into `docs/spec/`, builds the SDK docs, and then invokes
`mkdocs build` (or `mike deploy` when called as `scripts/build_docs.sh deploy`).

### Spec tooling

The devcontainer in `.devcontainer/` ships `protoc` 28.3, `buf`, `protoc-gen-jsonschema`, and `jq`
(see `.devcontainer/README.md`). `scripts/proto_to_json_schema.sh` converts the proto to JSON Schema.

## Erlang/OTP implementation (`erlang/a2a_erl/`)

`src/a2a_erl.app.src` describes the application as "A2A Agent-to-Agent Protocol Implementation in
Erlang/OTP" at vsn 0.3.0, depending on cowboy, gen_pnet, and mnesia. The `src/` directory holds 89
`.erl` modules; 71 of them are `yawl_*` modules that implement a YAWL-style workflow engine (orchestrator,
patterns, persistence, REST handlers, XES logging, human-in-the-loop) alongside the A2A server modules
(`a2a_task_statem`, `a2a_task_store`, `a2a_agent_card`, `a2a_http_handler`, `a2a_sse_handler`,
`a2a_push_notifier`). `rebar.config` sets `minimum_otp_vsn` to 27 and depends on cowboy 2.12.0,
jiffy 1.1.1, and gen_pnet 0.1.7; the `test` and `hotci` profiles add proper 1.4.0.

From `erlang/a2a_erl/README.md`:

```bash
cd erlang/a2a_erl
rebar3 compile
rebar3 shell          # server on http://localhost:8080 by default
rebar3 ct             # Common Test suites under test/
rebar3 dialyzer
rebar3 edoc
```

`erlang/a2a_erl/Makefile` wraps the Docker workflow: `make build-dev`, `make dev`, `make compose-up`,
`make test-unit`, and the `bump-*`, `publish-release`, and `rollback*` targets. Helm and plain
Kubernetes manifests are under `erlang/a2a_erl/helm/` and `erlang/a2a_erl/k8s/`.

A task handler implements the `a2a_handler` behaviour (`init/2`, `process/2`, `handle_message/2`,
`terminate/2`) and is started through `a2a_task_statem:start_link/2` with the `handler_module` option.
Server port, host, and scheme are read from `config/sys.config`.

## Integration components

- `elrmcp_bridge/`: `pyproject.toml` names the package `elrmcp-bridge` 0.1.0, "A2A integration bridge
  for elrmcp and Craftplan agents". The `Makefile` drives an Erlang release (`make compile`,
  `make start`, `make test`, `make init-bridge`, `make register-tools`); Python sources and a pytest
  suite sit next to it. Helm and Kubernetes manifests are under `deployment/`.
- `craftplan/`: the MCP server (`craftplan/mcp-server/`) and A2A agent (`craftplan/a2a-agent/`) are
  rebar3 applications. The `Makefile` builds both (`make mcp`, `make a2a`, `make docker-all`);
  `deploy.sh` manages the Docker Swarm stack (`./deploy.sh up|down|status|logs|scale`).
- `ggen/`: `ggen.toml` names the project `a2a-ggen` 0.2.0, "A2A Code Generation System for Erlang
  Applications". Its `Makefile` offers `make generate`, `make demo`, `make test-unit`, and
  `make docs`; ontologies are under `ggen/ontology/`.
- `config/`: `config/pyproject.toml` names the package `a2a-config` 0.1.0, "Configuration system for
  Craftplan MCP + A2A + elrmcp integration", with a `config/src/cli.py` entry point.
- `tests/`: `tests/pyproject.toml` names `craftplan-a2a-tests` 0.1.0, a pytest suite under
  `tests/unit/` covering the A2A client and server, config, and MCP (`tests/unit/auth/` holds only
  `__init__.py`, so auth is not a covered area).

## Contributing and governance

`CONTRIBUTING.md`, `GOVERNANCE.md`, `MAINTAINERS.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` are the
upstream documents and name the a2aproject maintainers; `.github/CODEOWNERS` still routes reviews to
the upstream teams. The license is Apache 2.0 (`LICENSE`). Issues and discussions for this fork are at
<https://github.com/seanchatmangpt/A2A>.

`docs/jira/` holds per-version survey notes for this fork (for example `docs/jira/v26.9.19/007-dirty-tree.md`,
an open item about committing or cleaning uncommitted paths).

## Repository status

Line counts below are taken from HEAD blobs, not the working tree, with this per-extension command:

```bash
git ls-tree -r --name-only HEAD | grep -E '\.erl$' | while read -r f; do git show "HEAD:$f" | wc -l; done | awk '{s+=$1} END{print s}'
```

| Item | Value | How it was derived |
|------|-------|--------------------|
| As-of commit | `d5b64f8` | `git -C /Users/sac/A2A rev-parse HEAD` |
| Branch | `main` (remote `https://github.com/seanchatmangpt/A2A`) | `git -C /Users/sac/A2A branch` |
| Primary language | Erlang (`.erl`, 166,258 lines in 298 files) | command above; next largest: `.py` 31,030, `.sh` 17,779 |
| Active source lines | 226,050 across `.erl` `.hrl` `.py` `.sh` `.js` `.proto` `.ttl` | same command with `grep -E '\.(erl\|hrl\|py\|sh\|js\|proto\|ttl)$'`, summed |
| Last commit | 2026-12-06 `chore: preserve in-flight work (sweep 2026-12-05)` | `git -C /Users/sac/A2A log -1 --format='%h %cI %s'` |
| README last changed | 2026-01-29 (upstream commit `59ea3f6`) | `git -C /Users/sac/A2A log -1 --format='%h %cI' -- README.md` |
| Status | active | last commit is two days before this draft (2026-12-08); 505 commits total (`git rev-list --count HEAD`); 18 since 2026-02-03 by "Test User" (13) and Sean Chatman (5) (`git log --since=2026-02-03 --format=%an \| sort \| uniq -c`) |

The fork-specific work (Erlang implementation, YAWL engine, bridges, generator) is not covered by
this status line beyond the commit dates above; the `docs/jira/` notes list open survey items.
