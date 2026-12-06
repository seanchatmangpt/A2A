# code-alignment — A2A v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/A2A`
- Branch at generation: main
- HEAD: 8ba2baad823f26660b9551bc104dca2263a69651
- Tracked files: 1026
- Tracked docs markdown: 100

## Build manifests (tracked at the commit above)
- `Dockerfile`
- `ggen.toml`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 30
- `.devcontainer`: 3
- `.gemini`: 1
- `.github`: 46
- `.mkdocs`: 2
- `.vscode`: 1
- `adrs`: 2
- `config`: 23
- `craftplan`: 79
- `docs`: 112
- `elrmcp_bridge`: 78
- `erlang`: 441
- `generated`: 5
- `ggen`: 120
- `infrastructure`: 47
- `scripts`: 9
- `security`: 6
- `specification`: 5
- `tests`: 15
- `vendors`: 1

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/A2A
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
