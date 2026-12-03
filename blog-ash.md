---
layout: default
title: "ash: zsh with an embedded agent inside"
canonical: https://pankajgarkoti.github.io/blog-ash
---

# ash: zsh with an embedded agent inside

*December 2026*

ash has the maximum power to weight ratio of any coding agent. It is zsh with a tiny agentic loop inside. Make ash your default shell and a coding agent is always there.

It gets unrestricted access to your shell because it is the shell. No app. No handoff. No second process. No context paste. That tiny shift in perspective gives it higher performance than full blown harnesses on most tasks.

## Watch one turn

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

The command runs. The agent reads the real output, edits the files, reruns the test and then says what happened. Every command appears as one `> ` line. A turn that runs a tool always gets one more pass, so the answer never disappears behind a tool call.

This is the whole idea. One prompt. Plain commands and plain English in the same surface.

## What it does

- Multi-file edits in one request.
- Compile and test loops that respond to fresh output.
- Plain English commits. No git command in the request.
- Long sessions past eight turns, with no numeric ceiling.
- Image attachments into the transcript and both provider wires.
- Background jobs with a shell id, an output file and a completion notification. The prompt returns while the job runs.
- Standing instructions from `AGENTS.override.md`, `AGENTS.md` and `CLAUDE.md`, global through parent directories to current. Nested instructions appear when commands touch their paths.
- `SKILL.md` discovery and use through the shell.
- Ash shells as orchestrator agents with `orch spawn ... --type ash`.

Every proposal runs at every level. There is no policy layer, allowlist, confirmation step or keyword request classification. `ASH_AGENT_ENABLED` is the opt in.

## Speed you can feel

Routing is hybrid plus CNN, compiled into the binary. The classical path takes 0.04 ms p99. The tiny head takes about 5 ms. The ceiling is 50 ms. No LLM routes your lines.

The messages array is append only. Earlier bytes never change, so provider caching hits. In a five turn real provider session, prefix reuse measured 99.57, 99.63, 99.66 and 99.83 percent from turn two onward. The cached prefix grew from 6,556 to 16,666 bytes.

The binary is one stripped C file of 3,284,968 bytes, about 10 MB peak RSS. No Python, Node, Electron, daemon or model server at runtime.

## It has been driven, not just built

The final build passed 339 C unit checks, 20 smoke tests, router parity 408 out of 408, the zsh pty suite 75 successful, 0 failures, 3 skips, and 219 Python tests. Every large change was then used in the playground with real provider turns.

A red build went green and committed itself. An image reached the wire as a media part. A long command returned control to the prompt and reported completion later. A tool call produced a final answer on the next turn. Failures went into a quirks file and several were fixed. That is how the loop got good.

## Where it stands

The router is English only. There is no MCP, LSP, TUI or tool registry. Model vision was not tested. Every proposal runs, including destructive ones. The shell is yours and ash treats it that way.

The beta is opt in. Your shell changes when you decide it should.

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
