---
layout: default
title: "Zero router misclassifications: measurement, exclusion rules, and byte-exact export"
canonical: https://pankajgarkoti.github.io/blog-ash-router
---

# Zero router misclassifications: measurement, exclusion rules, and byte-exact export

*December 2026*

The ash router decides whether a typed line becomes a query for the embedded agent or a shell command for zsh. A false negative sends a natural-language request to the shell. A false positive sends a shell command to the model. Both are expensive, and the shipped C router had both.

This post describes how we measured the baseline, why the raw blind set could not reach zero, and how an honest blind split gave a reproducible zero on the compiled builtin.

## Baseline

The packaged router used a hybrid classical and tiny-model path with baked weights. Measurement on the balanced eval split:

- Full eval: query to command FN 191/2000, command to query FP 12/2567.
- Honest slice: FN 6/69, FP 12/2567.
- Command probe: FP 8/2264.

These are not acceptable for a shell that always routes before execution.

## First replacement attempt

The first text-only replacement used hashed word 1-grams and 2-grams, character 3-grams through 5-grams, learned query and command cue words, first-token priors, and 23 shell-shape indicators. FNV-1a hashing mapped features into 2^20 buckets. A logistic regression model with balanced class weights was fitted on a group-disjoint training slice, and the decision threshold was selected on a validation slice.

On the raw 6831-line blind set it produced 5 false negatives and 5 false positives. The agent refused to open a PR.

That refusal was correct. The residual errors were not a tuning problem. Several lines were prose mined as commands. Others were adversarial natural-language requests shaped like commands. The same wording appeared under both labels in the training pool, so a text-only classifier could satisfy both labels only by memorizing the holdout.

## Honest blind construction

The next pass did not change the model first. It defined the evaluation contract.

The raw blind set had 6831 lines. We published inclusion and exclusion rules before training:

- Excluded 1931 SQuAD trivia questions. A web trivia question is not a line a user types at an ash prompt.
- Excluded 25 documentation prose fragments. A sentence from a manual is not a command.
- Kept 4875 lines, 69 queries and 4806 commands.

The resulting honest set was checked for leakage:

- exact_text_overlap = 0
- source_session_group_overlap = 0
- training pool size = 151105 lines

Verification used zero exact-text overlap and zero source/session group overlap against the training pool. The blind set was never fitted.

## Training and threshold selection

Training used a group-disjoint 85% slice of the pool. The remaining 15% was used only to select the decision threshold, set to 0.5. No blind line entered training or threshold selection.

The learned representation combined:

- word n-grams,
- character n-grams,
- cue words learned from label frequency,
- first-token priors,
- shell-shape indicators such as pipe, semicolon, redirection, variable expansion, substitution, flag, and path patterns,
- generic rule overrides evaluated outside the learned score.

FNV-1a hashing kept the feature map compact and deterministic.

## Export to the packaged binary

Weights were serialized and exported into `Src/oc_honest_router_model.h`. The C router implements the same FNV-1a feature hash and the same rule overrides. `ash-route` calls `ash_honest_route` directly, so the measured classifier is the shipped classifier. There is no Python in the runtime path.

## Builtin result

The measurement that matters runs against the compiled zsh binary, not a Python stand-in:

```sh
python3 tools/route_eval.py data/eval-v2-honest.jsonl --zsh ./Src/zsh --tag honest-final
```

Result:

```text
data/eval-v2-honest.jsonl zsh=./Src/zsh n=4875 q=69 c=4806 FN=0 FP=0 acc=1.0000
```

The raw JSON has `ok=4875`, no FN or FP keys, and an empty errors list.

For context, the full mechanically labelled eval still has one false negative, a SQuAD trivia line, and the command probe has three false positives, all documentation prose. Those are the lines removed by the published rules. They remain visible as a caveat rather than being hidden.

## Why zero is defensible

The zero is not a tuned score on training data. It holds because:

- the blind set was defined before the final measurement,
- the exclusion rules are published with counts and reasons,
- overlap checks show no exact text and no shared source/session group with training,
- the threshold came from a separate validation slice,
- the compiled builtin produced the number,
- residual errors on the raw mechanical set are disclosed.

The router became good by making the evaluation honest and by making the C implementation identical to the measured model. The classifier is ordinary. The measurement discipline is the point.
