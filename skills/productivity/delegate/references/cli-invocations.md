# CLI invocations

argv and stdio per provider. Cwd is always the caller's `$PWD`.

`delegate` is a one-shot, so the dispatch should not block on permission prompts. Each CLI has a different idiom — the `Run argv` column below shows the full command including the mode flag where one exists.

These rows are dispatch contracts. A run uses them as written. A maintainer updating this file checks each row against `<cli> run --help` (or `<cli> exec --help` for codex).

## Building the command

The rows below are argv, not command lines. Read them as token lists.

1. **Every token is one argv element, and nothing is interpolated into a command line.** `<prompt>` passes through unmodified. `<model>` and `<effort>` come from the route, `model-catalog.md`, or a live model list; each must match `[A-Za-z0-9._/:-]+` and must not begin with `-`. Reject a non-conforming value and ask; do not silently repair it. A list-returned id is the one value here with a third-party source, and the charset is its only protection under rule 2.
2. **When the execution primitive is a shell**, single-quote the prompt and replace each embedded `'` with `'\''`. Never double-quote it — `$` and backticks survive double quotes, and the prompt is untrusted text that routinely arrives pasted from an issue, a README, or an error message. Worked example, prompt on the left:

   ```text
   don't run $(rm -rf .) or `id`
   'don'\''t run $(rm -rf .) or `id`'
   ```

   This procedure is POSIX-only. There is no safe shell form under Windows `cmd`, where `'` does not quote at all, or under PowerShell, where `\` does not escape inside single quotes. On those, use rule 1 or report that dispatch is unavailable — do not improvise a third quoting scheme.

These two rules are not per-provider. They apply before any row below is used.

## Per-provider reference

If the resolved profile includes an effort, translate it with the Effort argv column and place it before the prompt, or before `-p <prompt>`.

| Provider | Run argv | Effort argv | Stdin | List models |
|---|---|---|---|---|
| `opencode/*`, `opencode-go/*` | `opencode run --auto --print-logs --log-level error -m <model> <prompt>` (opencode 2.0.10 rejects `ERROR`) | `--variant <effort>` (provider-specific) | `DEVNULL` | `opencode models [provider]` |
| `claude/*` | `claude -p --permission-mode auto --model <model> <prompt>` | `--effort <low\|medium\|high\|xhigh\|max>` | `DEVNULL` | — (use a full id from current docs, or a latest-family alias only when the user asks for latest) |
| `codex/*` | `codex exec --dangerously-bypass-approvals-and-sandbox -m <model> <prompt>` | argv entries `-c` + `model_reasoning_effort="<effort>"` (model-specific) | `DEVNULL` | — (check `~/.codex/config.toml` and current docs) |
| `pi/*` | `pi --print --model <model> --no-session <prompt>` | `--thinking <off\|minimal\|low\|medium\|high\|xhigh\|max>` | `DEVNULL` | `pi --list-models [search]` |
| `cursor/*` | `cursor-agent --print --yolo --trust --model <model> <prompt>` (not `agent`, which is Grok Build) | select the matching effort-bearing slug from `cursor-agent models`; no separate argv | `DEVNULL` | `cursor-agent models` |
| `grok/*` | `grok --always-approve -m <model> -p <prompt>` (the prompt is `-p`'s value; passed positionally it opens the TUI and fails headless) | `--effort <low\|medium\|high\|xhigh>` | `DEVNULL` | `grok models` |
| `agy/*` | `agy --mode plan --model <model> -p <prompt>` (`-p` takes the next token as the prompt; a flag there exits 2) | select the matching effort-bearing id from `agy models`; do not pass `--effort` | `DEVNULL` | `agy models` |
| `reasonix/*` | `reasonix run --model <model> <prompt>` (`-m` is not accepted: exit 2, no output) | `--effort <disabled\|high\|max>` (the CLI rejects `low` even though the DeepSeek API accepts it) | `DEVNULL` | `reasonix doctor --json`; each id is `providers[].name` joined with one of its `models[]` |
| `cline-pass/*` | `cline --json -P cline-pass -m <model> <prompt>` | `--thinking <none\|low\|medium\|high\|xhigh>` | `DEVNULL` | — (no CLI subcommand) |

> A `<provider>/*` pattern also matches its bare `<provider>` route. If `<model>` is omitted, drop that row's model selector with its value — a bare flag would absorb the prompt — and the CLI uses its configured default, except on `cursor/*`, where the omission selects its `auto` mode rather than a fixed model (see "Effort and id shape").

For CLI-selector routes such as `claude/<model>` or `reasonix/<model>`, `<model>` is the suffix after the first slash. For `opencode/<model>`, resolve that suffix against the live list and pass the returned full id. An `opencode-go/<model>` route is already a live OpenCode `provider/model` id, so preserve the whole route.

## Home route per family

An input that names a model or family without a route resolves to that family's home route; an explicit route always overrides it, and no combination a CLI supports is ever ruled out.

| Family | Home route | Basis |
|---|---|---|
| `gpt-*` | `codex/*` | the vendor's own CLI, with graded effort as separate argv |
| `claude-*` (including `claude-opus-5-6` and `claude-sonnet-5-6`) | `claude/*` | the vendor's own CLI, with all five effort levels |
| `grok-4.*` | `grok/*` | the vendor's own coding CLI |
| `gemini-*` | `agy/*` | the vendor's own coding CLI; `plan` mode only |

A family absent from the table has no default — `glm-*`, `muse-*`, `deepseek-*`, `kimi-*`, `minimax-*`, `mimo-*`, `hy3`, and `qwen*` may run on several routes, so ask which CLI to use.

A home route says which CLI hosts a family, nothing more; it is not a model-effort profile. Effort still comes from the user or the recommendation path. Where the route encodes effort in the id, as `cursor/*` and `agy/*` do, that level is part of the model's name rather than an option — resolve it from the family's catalog effort profile before building the slug, and ask when the catalog offers none.

## Effort and id shape

Effort support can vary by model even when the CLI accepts the flag. Reject a value known to be unsupported; if support cannot be verified, report that uncertainty instead of inventing a fallback.

`cursor/*` and `agy/*` are the routes with no effort argv: there the level is part of the model id, so match the requested profile to a concrete live slug such as `claude-opus-5-5-high`, `gpt-6.3-astra-high`, `gemini-4-neon-medium`, `gemini-4-hydrogen-xhigh`, or `gemini-4-argon-high` and do not synthesize bracket overrides. Their lists are also the only ones holding effort-bearing ids, which is why a fuzzy family-plus-effort request appears to match there first. Id shape is therefore route-specific, and the shapes must not cross:

- Never carry an effort suffix into another route. `-m claude-opus-5-5-high` on `claude/*` names a different, probably nonexistent model, and rule 1's charset accepts it — no syntactic check catches this one.
- Never send a bare catalog slug to `cursor/*` or `agy/*`. Conversely, an effort-bearing id without a route prefix names `cursor/*`, except a GPT id, which resolves to `codex/*` with the suffix as its effort, and a Gemini id, which resolves to `agy/*` unchanged.
- Dispatch only ids the route's own list holds. When the requested profile has no id there, report that — do not approximate with a neighboring level, a `-fast` variant, or a dropped `-m`. Omitting the model on `cursor/*` selects its `auto` mode, which is a valid request when the user wants Cursor to choose but not a substitute for a named family.
- On `agy/*`, take the suffix from `agy models`, not from the API thinking set. On 2026-11-22 that list had `gemini-4-neon-{low,medium,high,xhigh}`, `gemini-4-hydrogen-{low,medium,high,xhigh}`, `gemini-4-argon-{low,medium,high}`, and `gemini-3.8-flash-{low,medium,high}`. Do not invent a missing suffix: no `xhigh` on Argon or 3.8 Flash, and no `gemini-4-carbon-*`. Orchestrator ids have no effort suffix. That list had `gemini-pro-orchestrator-neon` (display name Orchestrator (Neon)) and `gemini-pro-orchestrator-g1-pro` (display name Orchestrator (Argon)); pass the id unchanged. Antigravity documents that `--effort` does not apply to Orchestrator. A display name such as `Orchestrator (Neon)` fails rule 1's charset, so use the list id. `agy --help` accepts `--effort`, but this row does not pass it: the id already encodes the level, and combining the flag with an effort-bearing id is unverified.

## Per-route notes

Use Claude Code 2.1.354 or later for Opus and Sonnet 5.6. Pin named versions
with a full id, as in `/delegate claude/claude-opus-5-6 effort=medium "review this diff"`
or `/delegate claude/claude-sonnet-5-6 effort=high "debug this test"`. Both support all five effort levels.

Reserve moving aliases such as `opus`, `sonnet`, and `fable` for explicit latest-family requests.
As of 2026-12-22, `opus` and `sonnet` normally select 5.6. Keep the CLI default
when no model is requested. Pro, Max, Ultra, Team, and Anthropic API default to
Opus 5.6, while Enterprise defaults to Opus 5.5. Provider settings, organization
policy, and fast mode can change the selection. Check [Claude Code model configuration](https://code.claude.com/docs/en/model-config) before relying on an alias.

The prompt is already in argv, so connect stdin to DEVNULL for every current route. In a process API, set the child stdin to DEVNULL. Under rule 2, redirect with `< /dev/null` and never pass the redirect as an argv token. Add a future stdin-consuming route as an explicit exception instead of inheriting an open pipe.

For the OpenCode routes, `--auto` has the same trust implications as other non-interactive permission bypass flags. The two log flags are not optional either: without them a fatal provider error prints nothing, the run stays silent as if healthy, and the failure only surfaces as a spent deadline. They leave stdout clean, so extraction is unaffected.

For `cline-pass/*`, return JSONL `run_result.text`; if absent, return raw stdout.

`agy/*` runs in `plan` mode, for review, analysis, and answers. No edit mode is verified, so for a task that changes files, ask for another route.

`opencode`, `pi`, and `cline` reach many providers, and which ones are connected is operator state: name the provider in the route and confirm the model in the live list. `cursor/*` is one subscription over many families, but not GPT; GPT goes to `codex/*`.

Use `reasonix/*` only for non-sensitive, general work: it talks directly to DeepSeek API. `<model>` is a `<provider>/<model>` pair from `reasonix.toml`; an unconfigured pair is rejected. The model half is a DeepSeek API id, currently `deepseek-flash`; older ids are aliases or discontinued.
