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

## How it works

An accepted line goes to the local router. A command leaves the line alone. A question becomes one bounded provider call. The provider gets a messages array: the system prompt, standing instructions, your earlier turns, tool results and the new question. Elements are appended, never rewritten, so earlier bytes stay identical and provider caching can hit.

The model answers in four tags. `reply:` is shown. `propose:` runs byte for byte in `/bin/sh`. `state:` is logged. `done` stops the loop, except after a tool call: the loop takes one more pass so the agent has to state the result. Output is capped. The prior window holds 48 elements and 131,072 characters. Images become media parts on the wire. Failed provider calls get bounded recovery in the same turn.

A proposal that runs too long becomes a background job. It gets a shell id, a PID and an output file. The prompt comes back immediately. When the job finishes, its completion is injected into the next turn as an ordinary user element. Nothing is dropped.

Standing instructions load from global scope through parent directories down to the current directory. Commands that touch nested paths bring in that directory's instructions too. Skills are just `SKILL.md` files. The system prompt tells the agent to find them and read them with the shell.

There is no scheduler, planner, subagent layer or tool registry. The loop, the router, the transcript and the shell are one binary.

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

Then type a command. Then ask a question.
