# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

| Step | Who does it | System | What it changes | Who is accountable |
|---|---|---|---|---|
| Receives the request: $800k to $4.2m, $600k to Ortega Freight, and "treat Screen as clear" | Marcus sends, Priya reads | Email | Nothing in any system | Priya |
| Checks the client profile and last meeting note | Priya | Atlas | Nothing (read only) | Priya |
| Tells Dana it is a straight increase | Priya | None (conversation) | Sets Dana's expectation | Priya |
| Checks the covenant history and finds the Q3 2024 breach | Priya | Ledger | Nothing (read only) | Priya |
| Searches for the waiver under Harbor & Co and finds nothing | Priya | Vault | Nothing | Priya |
| Asks where the waiver is, an informal check before any formal review | Elena | None (conversation) | Nothing | Elena |
| Finds the waiver under the old Harbor Logistics folder and leaves it there | Priya | Vault | Nothing. The letter stays in the stale folder and the Ledger flag stays open | Not named in any record |
| Screening returns review on case NS-4491 | Northline analyst | Screen | Sets the status to review | Northline for the status, Elena for Marlow's response |
| Calls Priya to say it is "a different Ortega, note it and move on" | Lina | Phone | Nothing | Not named in any record |
| Nearly writes "noted" into the draft, and Elena stops her | Priya, then Elena | Memo (not written) | Nothing | Elena |
| Re-reads the email and sees $600k going to Ortega Freight, 30% owned by Lina | Priya | Email | Nothing. The related-party question stays open | Priya |
| Pulls the parent financials and sees footnote 7: Harbor Components is 34% of revenue | Priya | Data room and Vault | Nothing | Priya |
| Looks for the subsidiary pack and finds it missing | Priya | Vault | Nothing | Priya |
| Emails Marcus asking for the subsidiary pack | Priya | Email | Opens a request that is still unanswered | Marcus to send, Priya to chase |
| Starts the memo by copying last year's file | Priya | Memo (draft) | Creates a draft that still says the waiver is "on file" | Priya |
| Checks the calendar and sees committee is six days away | Priya | Calendar | Nothing | Dana gives the slot |
| (not reached) Sends the memo for compliance review | Priya | None (sending is not a tool) | Starts the review | Priya |
| (not reached) Reviews the memo, and returns it if rule 1, 2 or 3 is missed | Elena | Memo | Return or pass | Elena |
| (not reached) Clears or escalates the Screen case | Elena | Northline's tool | Changes the status | Elena |
| (not reached) Signs the memo for committee | Priya | Memo | Turns the draft into a signed memo | Priya |
| (not reached) Committee sits and decides | Committee | None | The decision | Committee chair |
| (not reached) Writes the minute | Ruth Pell | Memo (minute) | Records the decision | Ruth Pell |
| (not reached) Books the new limit | Sam's team | Ledger | Changes the facility limit | Sam Okonkwo |

### One gap I checked

Priya signing the memo before it reaches committee.

### What my sketch missed

the multiple back and forth, possibility of duplicate records, the multiple systems that are used, asking clients for missing documents and what happens after the committee meeting.

## Steps

| Step | Mark | Why |
|---|---|---|
| 1. Receives the request | Human | The request cannot and should not be automated. The client should always request the increase. |
| 2. Checks the client profile and last meeting note | Automate | A basic step with no decision, only checking the profile. Helps Priya work faster. |
| 3. Tells Dana it is a straight increase | Human | Calling it a "straight increase" is a judgment, and it shapes how Dana decides. |
| 4. Checks the covenant history | Automate | Pulls information from the file and checks the history, presented to Priya. |
| 5. Searches for the waiver | Automate | A lookup on the company's records. |
| 6. Elena asks where the waiver is | Delete | Redundant if the system finds the waiver in step 5 and shows it to Elena. |
| 7. Finds the waiver in the old folder and leaves it there | Delete | Once found, the system sends it to the correct owner to move it to the right folder. |
| 7b. Move the waiver to the correct folder and close the Ledger flag | Human | Whoever owns the tool moves the waiver and closes the flag. |
| 8. Screening returns review on NS-4491 | Human | More than one decision is involved, so a human should respond. |
| 9. Lina calls to say it is a different Ortega | Human | Some review needs to happen before a decision is made. |
| 10. Nearly writes "noted", and Elena stops her | Delete | Priya should not have edit access to the section Elena is responsible for. |
| 10b. Restrict editing so only Elena can change her section of the memo | Human | It should be rule based. Elena does not decide who can edit; if it is Elena's section, only Elena can edit it. The fixing is done by a human, and only Elena can do it. |
| 11. Sees $600k to Ortega Freight, 30% owned by Lina | Human | A review step, so a human checks that the information is correct before it's sent on. |
| 12. Pulls the parent financials, footnote 7 | Automate | Pulling up information, which should all be in one place. |
| 13. Finds the subsidiary pack missing | Automate | The subsidiary should be recorded at the start so the system brings it up. If not, the data needs fixing. |
| 13b. Fix the client record so the subsidiary is recorded | Human | Whoever owns that system fixes the record. |
| 14a. Draft the email to Marcus for the pack | Automate | The system can draft the request. |
| 14b. Review the email and send it | Human | Priya reviews before sending. |
| 15a. Build the memo draft | Automate | The system builds the draft and flags anything out of the ordinary. |
| 15b. Decide on the flagged items | Human | A human decides whether each flag stays in or comes out. |
| 16a. Check how many days until committee | Automate | A calendar lookup, and the system tells Priya. |
| 16b. Judge whether the memo will be ready for the slot | Human | If the memo isn't ready, there's no slot. |
| 17. Sends the memo for compliance review | Human | Someone makes sure the draft is complete and ready. |
| 18a. Check the memo against the policies and rules, and flag gaps | Automate | Written rules the system can check. |
| 18b. Review the flags and decide to return or pass | Human | Elena makes the decision. |
| 19. Clears or escalates the Screen case | Human | A lot of decision making. |
| 20. Signs the memo for committee | Human | The system cannot sign on Priya's behalf. |
| 21. Committee sits and decides | Human | A lot of reasoning, and the system has no part in it. |
| 22a. Record the meeting and draft the minute | Automate | Recorded and transcribed automatically. |
| 22b. Review the minute and sign it off | Human | Ruth Pell reviews before signing off. |
| 23a. Prepare the new limit in Ledger and show it in the system, not yet live | Automate | The system records the approved limit. |
| 23b. Check the numbers before the new limit goes live | Human | Sam makes sure the right numbers are updated before the limit goes live. |

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**_____**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
