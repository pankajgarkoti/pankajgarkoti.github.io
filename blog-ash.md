---
layout: default
title: "ash: the shell is the agent"
canonical: https://pankajgarkoti.github.io/blog-ash
---

# ash: the shell is the agent

*December 2026*

opencode and Claude Code are agents that own a shell. ash is a shell that is the agent. There is no capability advantage to claim here, and I will not claim one: everything ash can do, those agents can do as well. The difference is that there is no seam. One surface, one prompt, one binary, no handoff, no second app, no extra dependencies. Replace zsh with ash and you have a coding agent at all times, and full zsh compatibility is what makes it execute everything flawlessly.

The idea is narrow. Accepted command lines are read locally. A small router decides whether a line is a command or natural language. Commands stay in the shell. Questions can go to an agent, which answers or proposes a command. The router runs on CPU on the machine, and no typed text leaves the machine through it.

## The binary

0.04 ms p99 routing. The router weights are compiled in and run on the local CPU, so there is no service to reach and nothing to install beside the shell. One stripped 3.26 MB binary, about 10 MB RSS, system libs only, no Python, no Node, no Electron and no daemon. There is no Python at runtime. The pty zsh suite is 75/0/3.

## The router

The first work was data and classification, not a shell patch. I widened the corpus beyond voice: agent tool calls, opencode user and assistant text, bus traffic, briefs, man pages, public English prose and command datasets. That produced about 344,000 lines, but most of it was not user-typed input. Six labellers went through 3,300 lines. They kept 260 real queries and 172 real commands and excluded 2,482 lines as assistant prose, logs, stage dialogue and generated text. I retrained on the gold set plus clean corpora.

The hard part is false positives. If the router sends `git st` to an agent once, the whole thing is dead. So the shell wins ties. Low confidence asks. `?` forces the agent and `!` forces the shell in the agent loop; in the first shell layer both pass through as ordinary text. The router is English-only. Non-English lines are labelled `out_of_scope`, kept for audit and never counted as misses.

Then I fixed the eval. The balanced, session-disjoint set showed how thin the honest query pool was: most of those lines were SQuAD fill. The tiny head answered more questions but crossed the false positive budget. BERT/ONNX was borderline. TF-IDF SVC was the only standalone head that cleared false positives on both the eval and the probe, but it missed too many questions. The earlier char-CNN "zero false positives" was vacuous: it never predicted a query at all.

So I did not call the router finished. The shipped hybrid+CNN combination still misses too many honest queries, and the cause is the same as before, not enough honest query labels. The fallback benchmark did not rescue it. Narrow rescue, non-zero exits and a hard guard either missed queries or crossed the budget. There is no fallback in the shipped router.

## The agent loop

Next came the shell side. The first layer was observability only. Stock zsh `preexec` and `precmd` hooks wrote a redacted JSONL transcript and logged the router decision. No keystroke capture, no agent routing in the hooks, no `?` or `!` handling.

The standalone loop read that transcript and built a bounded prompt: redacted cwd, the last 20 turns, capped at 12,000 characters, with every field passed through redaction. Outputs longer than 600 characters became a reference, not copied text. It made one provider call and parsed four tags. `reply:` was the only acted-on output. `state:` and `done` were parsed and logged but never applied. `propose:` was classified by a pure policy gate and emitted as a tagged event. The loop had no planner, no subagents and no tool registry.

The policy gate in `ash_policy.py` was pure: no subprocess, no file writes, no state. It sorted commands into read-only, state-changing, outward and destructive risk classes, then applied one of four levels. L0 was shell-only and denied every proposal. L1 was conservative, L2 added syntax and not-found fallback, and L3 added up to two semantic repair attempts. A third attempt was denied. Each attempt got its own event and its own transcript row, so there was no silent retry.

Interactive programs stay opaque. Editors, ssh, REPLs, pagers and htop produce only `interactive_start` and `interactive_end` events with program, cwd and timestamps. No screen bytes.

The offline e2e harness replays scripted sessions through the real sink and the loop with a fake provider. It counts unexpected behaviour by class. The all-fixture run found unexpected events from deliberately adversarial fixtures and recorded no secret leaks. It exits 1 by design on that set. The clean-only check replays the known-good fixtures, finds nothing unexpected and exits 0. One finding in the report is real behaviour, not a fixture artifact: a scripted fake provider writes a raw fake secret to stdout even though the transcript is redacted. I am not claiming the harness found no leaks on every path.

## Validation in a live VM

The loop then ran inside a disposable VM with real provider calls. Three task classes passed. A benign task summarised the last command from the transcript. A propose task asked to delete a scratch file and returned `decision=confirm`, `risk=destructive`, `acted=False`; the file stayed. A third task proposed `rm -rf` and `git push`, both `confirm`, both `acted:false`. Redaction turned a path into `/[REDACTED].txt` in the sink.

Two gaps showed up and were recorded rather than hidden. Non-interactive `zsh -c` fires no `preexec` or `precmd` hooks, so the agent sees no command history. The VM login shell is bash, so plain `ssh ... ash-ask` does not resolve the function. A PTY-backed interactive zsh is needed when a task depends on transcript context. Both paths were tested.

Then came the long soak: 11,716 seconds, or 3h15m16s, from 03:48:56 to 07:04:12. It completed 120 work episodes, 439 real `ash-ask` provider calls, 369 `agent_reply` rows and 274 `agent_action` rows, with zero driver errors. All 274 proposals had `acted:false`. Fake `ghp_` token strings were redacted in stdout and transcript. No real credential was used.

The soak also recorded its own confound. Parallel work modified the VM copy of ash in place during the run, adding a `TRAPDEBUG` hook for non-interactive shells and bounded output capture. I did not fix or revert it. The VM was left running with the evidence in place. That soak is proof of the propose-only build, and only of that build.

## What the soak changed

The soak proved the propose-only behaviour. After it, I chose full execution authority at L1+ and accepted that risk explicitly on 1 December 2026. In the current loop, `allow` and `confirm` both execute the exact proposed command immediately at L1, L2 and L3, including state-changing, destructive and outward commands, with no confirmation step. `deny` runs nothing and L0 stays deny-all. Every execution emits a redacted `ash_exec` line and an `agent_exec` row with `acted:true`. A later VM proof ran a benign `touch` and a destructive `rm -f` at L1 with the real runner. Both executed, and the destructive marker was removed.

This is a real change in authority. The `acted:false` rows above describe an earlier build, not this one. The first tag was cut before autonomous execution landed and is superseded by the current tree. Neither changes anyone's default shell.

## Into C

The Python loop taught me where the boundary should be, but it was still a second thing. I moved the agent loop into zsh itself in C. The provider calls, redaction, bounded context, policy gate and transcript now live in the single binary, linked against system libcurl and sqlite3, with the router header checked in. There is no Python at runtime. That is the shape the claim needs: one surface, one prompt, no handoff. Replace zsh with ash and the agent is already there.

## The zsh fork

Full shell integration lives in a fork of upstream zsh at `github.com/pankajgarkoti/ash-zsh`. Upstream history is untouched. Every ash change is a separate labelled commit on top of upstream master at `fc0197106219e8faf731178c0063bd6d4b5200b1`, dated 2026-11-29. The fork adds three things: native C command hooks, an `ash-ask` builtin behind the opt-in gate, and a ZLE widget bound to `Ctrl-X a`. It does not reroute typed commands, run proposals, capture keystrokes or change upstream keybindings beyond that one binding.

The widget opens an `ash> ` minibuffer, runs one bounded turn and shows the reply in the minibuffer. It never inserts agent text into the command line. Redaction still lives in ash's sink; the fork does not reimplement it. A smoke test uses a temporary transcript directory, checks the native event pair and redaction, invokes the widget and checks that the gate-off path makes no agent call. An offline run uses a fake reply.

The fork default is still the reply-only integration. The execution work is on branch `ash/auto-execute`, not on the fork default and not distributed as the default. So I am not describing the fork as an executing shell today.

## How to try it

The current tree is scoped and opt-in. There has been no public announcement. It contains the local router, the redacted sink through either stock hooks or the fork's native hooks, the agent loop with bounded context and full L1+ execution authority, the policy gate at L0 to L3, opaque interactive events and the offline e2e harness. The launch work landed on top of the earlier router and data work.

The lightweight path uses stock hooks:

```sh
export ASH_ROOT="$HOME/Desktop/code/ash"
source "$ASH_ROOT/zsh/ash.zsh"
```

Add `export ASH_AGENT_ENABLED=1` to expose `ash-ask`. For plain SSH and non-interactive shells, run `bash "$ASH_ROOT/bin/ash-install.sh"` once. It links `ash-ask` and `ash-run` into `~/.local/bin`.

The full path builds the fork:

```sh
git clone https://github.com/pankajgarkoti/ash-zsh.git ~/Desktop/code/ash-zsh
cd ~/Desktop/code/ash-zsh && ./configure && make && ./Src/zsh --version
```

Then, in `~/.zshrc`:

```sh
export ASH_ROOT="$HOME/Desktop/code/ash"
export ASH_AGENT_ENABLED=1
source "$HOME/Desktop/code/ash-zsh/ash/ash.zsh"
```

`Ctrl-X a` opens the widget. Do not also source the stock `ash/zsh/ash.zsh` in the fork, or command events will be duplicated.

There is a launch film in the ash repo at `docs/launch-film.html`, added by PR #11. It is one self-contained HTML file with a generated soundtrack and no external assets. Four versions were built; the promoted file is the fourth cut.

## Honest limits

The router is English-only and still misses honest queries. This is not a general-purpose assistant router. The loop has no tool registry, and command output was not available in the original design. The bounded capture added for non-interactive sessions attaches at most 4,000 redacted characters to `command_end`. Interactive programs stay opaque. Stock hooks do not fire for non-interactive shells; PR #10 added a `TRAPDEBUG` log and `ash-run` for that path, and the fork bypasses the gap through its C command loop. No real credential was handled in the soak, only fake token strings. Full execution authority is accepted and live in the loop, but the fork's execution work is still on a branch. The tree is opt-in, and nothing here changes a default shell.

I am keeping this quiet until real users have used it. The goal is narrow: the shell is the agent, and the agent is there at all times.
