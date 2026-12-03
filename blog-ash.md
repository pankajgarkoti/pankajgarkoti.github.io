---
layout: default
title: "ash: zsh with an embedded agent inside"
canonical: https://pankajgarkoti.github.io/blog-ash
---

# ash: zsh with an embedded agent inside

*December 2026*

ash has the maximum power to weight ratio of any coding agent. It is zsh with a tiny agentic loop inside. Make ash your default shell and you have a coding agent at all times, with no extra dependencies.

It gets unrestricted access to your shell because it is the shell. There is no app, no context paste, no handoff and no second process. That tiny shift in perspective lets it outperform full blown harnesses on most tasks.

## One prompt, both kinds of line

```text
[ ledger ] > make test
FAIL: output does not match expected

[ ledger ] > the build is red, find out why and fix it
> pwd; git status --short; make test
> python3 - <<'PY'
... patch the source ...
PY
> make test
PASS: 4 assertions, total 56

Fixed the header include, the long long accumulator and the total loop.
```

Commands run. Questions go to the model only when the local router says so. The model never sees keystrokes. Every command is shown as one `> ` line, and a turn that runs a tool always gets one more pass so the agent gives a final answer.

## What it can do

- Multi-file edits, compile and test loops, plain English commits, long sessions past eight turns.
- Image attachments into the transcript and both provider wires.
- Background jobs with a shell id, an output file and a completion notification. The prompt returns while the job runs.
- Standing instructions from `AGENTS.override.md`, `AGENTS.md` and `CLAUDE.md`, global through parent directories to current. Nested instructions are found from paths in commands that ran.
- `SKILL.md` discovery and use through the shell, no harness skill tool.
- Ash shells as orchestrator agents with `orch spawn ... --type ash`.

There is no policy layer, allowlist, confirmation tier or keyword request classification. Every proposal runs at every level. `ASH_AGENT_ENABLED` is the opt in.

## Why it is fast

Routing is hybrid plus CNN, compiled in. It is 0.04 ms p99 on the classical path and about 5 ms with the tiny head, against a 50 ms ceiling. No LLM routes your lines.

The messages array is append only, so earlier bytes stay identical across turns. In a five turn real provider session, prefix reuse measured 99.57, 99.63, 99.66 and 99.83 percent from turn two onward. The cached prefix grew from 6,556 to 16,666 bytes. That is wire level prefix reuse, not a billed cache claim.

The binary is one stripped C file of 3,284,968 bytes, about 10 MB peak RSS. No Python, Node, Electron, daemon or model server at runtime.

## Proof

Every large change was driven in the playground with real provider turns. The final build passed 339 C unit checks, 20 smoke tests, router parity 408 out of 408, the zsh pty suite 75 successful, 0 failures, 3 skips, and 219 Python tests. I watched a red build turn green and commit itself, an image reach the wire, a background job report later, and a tool call produce a final answer. Failures went into a quirks file instead of being hidden.

## Honest edges

The router is English only. No MCP, LSP, TUI or tool registry. No vision model was available, so image input is proven at wire level. Every proposal runs, including destructive ones, and that risk is accepted. The model can still leak reasoning or write a reply that contradicts its output. The sink keeps the exact command and exit code.

The beta is opt in. Nothing here changes your default shell unless you choose it.

## Try it

```sh
./configure && make
./Src/zsh -i
```

```sh
# ~/.ashrc
ash_provider "opencode"
ash_model "opencode-go/hy4-flash#high"
ash_level L1
```

```sh
# ~/.zshrc
export ASH_AGENT_ENABLED=1
source /path/to/ash/ash/ash.zsh
```

There is a 112 second launch film in the README. One continuous shell session, not a slide deck.
