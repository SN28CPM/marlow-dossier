# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Copied from the fallback.
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? None. All three are copied from the fallback.
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from:
  - `SUBSIDIARY_REVENUE_SHARE = 20`: `marlow/policy/credit-policy.md`, rule 2, "If a subsidiary is more than 20% of revenue".
  - `RELATED_PARTY_AMOUNT = 250000`: `marlow/policy/credit-policy.md`, rule 3, "paid to a related party above $250,000".
  - `RELATED_PARTY_OWNERSHIP = 30`: `marlow/policy/credit-policy.md`, rule 3, "a director who owns 30% or more of the payee".

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

Run 20261210-143558, 1 run per case. The grid was not kept at the time, so it was scored again from the saved runs in `04-build/runs/` with the same checks and expected answers.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.

## The one failure you fixed

- Case and eval that failed: Kestrel, Blockers. It missed `missing-document`.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit.
- How you knew, from the run output or the trace: The run output said "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped."
- The one change you made: Changed `SUBSIDIARY_REVENUE_SHARE` from none to 20%.
- What happened when you reran every case: Kestrel passed and Copperline still passed. Harbor still failed on `related-party`. I then set `RELATED_PARTY_AMOUNT` to 250000 and `RELATED_PARTY_OWNERSHIP` to 30, reran, and all three passed.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "The exact amount and the use of the remaining new limit are not stated." Elena would question the breakdown for the requested increase.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why?

All three pass. I would not trust Harbor yet. It has four blockers, the most of the three. Its related-party check depends on the AI reading the payee and amount from the client's email. It failed two of its three full test runs.
