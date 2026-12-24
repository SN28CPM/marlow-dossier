# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam is the designated owner after handoff.  Priya understands all the steps and can reach out to the right people if there is a knowledge gap.

## Final pack, after testing

# Marlow pilot: support pack

For Sam Okonkwo (technical owner) and Priya Shah (domain champion). The embedded engineer leaves on 18 December 2026.

## 1. Who does what

| Person | Does | Does not |
|---|---|---|
| Sam Okonkwo | Owns the desk after handover, on the engagement letter's conditions. Takes problems with the tool. | Book a facility before the committee minute exists. |
| Priya Shah | Reads and corrects each draft. Signs what goes to committee. Moves the files in Vault. First to report a bad draft. | Own the tool. Clear Screen. |
| Elena Voss | Clears or escalates Screen. Returns a memo that breaks policy. | Fix the Vault folder. |
| Platform team | Reviews any pattern seen in more than one file. | |

Stop: harm has reached a customer, or the system acted outside its limits.
Fix today: the system is wrong or down, and nobody outside has been hurt.
Log it: it can wait for the review call.

## 2. Runbook entry: Missed blocker

**Symptom:** The draft's Open items list leaves out a real problem, or the memo describes a problem that the list does not show.

**How to confirm it:** Compare Open items with credit policy rules 1 to 3 and the Screen status. Then open the newest summary for that client in `04-build/runs/` and read "blockers" and "notes". "LIMIT NOT SET" means a rule was skipped.

**Usual cause:** A blank policy limit in `04-build/harness/find_blockers.py`. This caused the misses on Harbor and Kestrel in testing.

**Steps**

1. Priya: do not sign or send the draft. Tell Sam the client and the missing problem.
2. Sam: check the three limits against `marlow/policy/credit-policy.md`. They should be 20, 250000 and 30.
3. Sam: have any blank or wrong limit corrected.
4. Run every test: `python3 04-build/evals/run_evals.py`. All three cases must pass.
5. Run the client's file again.
6. Priya: check the new Open items list against the policy before signing.

**Stop and call when**

- the limits are right but the problem is still missing: call Sam.
- any test case fails: call Sam.
- the memo has already gone to compliance or committee: call Elena and Sam.
- the policy is unclear: call Elena.
- Vault information needs to be updated: Call Priya

**Who takes it next:** Sam. If it appears in more than one file, Sam sends it to the platform team.

**What to tell users:** "The draft for [client] may be missing a problem. Do not sign or send it. Check the file against the credit policy by hand. We will tell you when a corrected draft is ready."

## 3. Off switch

- **Who turns it off:** Sam Okonkwo.
- **When:** harm has reached a customer, or the system acted outside its limits.
- **How:** stop using the tool when the initial request email comes in.
- **Overnight batch:** Sam Okonkwo stops it.
- **Drafts already made:** archive them.
- **While it is off:** the team follows the manual process.
- **Who decides when to start using it again:** Elena Voss, Dana Ruiz and Sam Okonkwo, together.

## 4. Weeks 11 to 15

| Weeks | Dates | Phase | Who runs it |
|---|---|---|---|
| 11 to 13 | 21 December 2026 to 8 January 2027 | Hypercare | Sam Okonkwo |
| 14 to 15 | 11 to 22 January 2027 | Widen to the rest of the desk | The desk, led by Sam Okonkwo |

## 5. Platform note

- **Problem:** Vault files under the wrong legal entity.
- **Evidence:** 9 of 30 sampled returned files had this problem, across nine different relationship managers (`marlow/desk-sample.md`, quarter to 30 September 2026).
- **What we ask the platform team to do:** maintain the entities correctly, and check for duplicates before creating a new one.
- **Who sends it:** Sam Okonkwo, to the platform team.
- **By when:** before the wider rollout starts on 11 January 2027.

## Missing from the files

- Phone numbers, email addresses and support hours for anyone named here.
- How quickly Sam or Elena must respond.
- Who may edit `find_blockers.py`, and whether Sam has the access and skills to do it.
- Who covers for Sam or Priya when they are away.
- A named contact on the platform team.
- How to run a new client. The tool only accepts the three test cases today.
- Whether Sam's two conditions are met: a four-page handover, and two analysts running a file without Priya.

## What I kept, and why

Kept: Missed blocker

Why: Visibility - When we ran the test run the draft left out the subsidiary details (account and the payment ). Also for Dana a missing document is a deal breaker with respect to the agreed outcome. Danas expectations are also not met as the draft doesn't  show the missing information.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Stop

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Log it

Where Sam Okonkwo made a different call from mine, or could not: I had elenas step as log it and claude said stop.  it couldn't decide on these three:
 Wrong entity: who fixes the Vault folder?
Cycle time: what is the target, and what should he do when the alert fires?
Marked ready: what does "ready" mean, and where is the reason recorded?

What I changed in the pack: Added the meaning of Stop, Fix and Log it
Vault correction information and who to reach out to.
Added who to reach out to in the Stop and when call

Would they take on the desk with the pack: Not yet
