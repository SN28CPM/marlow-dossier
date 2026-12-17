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
| Receives the request: $800k to $4.2m, $600k to Ortega Freight, and "treat Screen as clear" | Human |  |
| Checks the client profile and last meeting note | Human |  |
| Tells Dana it is a straight increase | Automate | Note to dana can be automated |
| Checks the covenant history and finds the Q3 2024 breach | Automate | A database  check and includes that in the draft |
| Searches for the waiver under Harbor & Co and finds nothing | Automate | A database  check and includes that in the draft |
| Asks where the waiver is, an informal check before any formal review | Human |  |
| Finds the waiver under the old Harbor Logistics folder and leaves it there | Automate | system can check for duplicate entries |
| Screening returns review on case NS-4491 | Automate | A database  check and includes that in the draft |
| Calls Priya to say it is "a different Ortega, note it and move on" | Human |  |
| Nearly writes "noted" into the draft, and Elena stops her | Human |  |
| Re-reads the email and sees $600k going to Ortega Freight, 30% owned by Lina | Automate | System can check and point it out in the initial draft |
| Pulls the parent financials and sees footnote 7: Harbor Components is 34% of revenue | Automate | A database  check and includes that in the draft |
| Looks for the subsidiary pack and finds it missing | Automate | A database  check and includes that in the draft |
| Emails Marcus asking for the subsidiary pack | Automate | the email can be automated |
| Starts the memo by copying last year's file | Automate | Draft a copy based on last years file |
| Checks the calendar and sees committee is six days away | Human |  |
| (not reached) Sends the memo for compliance review | Human |  |
| (not reached) Reviews the memo, and returns it if rule 1, 2 or 3 is missed | Automate | the system would be able to check the logic and present results |
| (not reached) Clears or escalates the Screen case | Human |  |
| (not reached) Signs the memo for committee | Human |  |
| (not reached) Committee sits and decides | Human |  |
| (not reached) Writes the minute | Automate | Meeting minutes would be transcribed |
| (not reached) Books the new limit | Human |  |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Tells Dana it is a straight increase | ✓ |  |  |  | ✓ | 2 |
| Checks the covenant history and finds the Q3 2024 breach | ✓ |  |  |  | ✓ | 2 |
| Searches for the waiver under Harbor & Co and finds nothing | ✓ |  |  |  | ✓ | 2 |
| Finds the waiver under the old Harbor Logistics folder and leaves it there | ✓ |  |  |  | ✓ | 2 |
| Screening returns review on case NS-4491 | ✓ |  | ✓ |  | ✓ | 3 |
| Re-reads the email and sees $600k going to Ortega Freight, 30% owned by Lina | ✓ |  |  |  | ✓ | 2 |
| Pulls the parent financials and sees footnote 7: Harbor Components is 34% of revenue | ✓ |  | ✓ |  | ✓ | 3 |
| Looks for the subsidiary pack and finds it missing | ✓ | ✓ | ✓ |  | ✓ | 4 |
| Emails Marcus asking for the subsidiary pack | ✓ |  |  |  | ✓ | 2 |
| Starts the memo by copying last year's file | ✓ | ✓ | ✓ |  | ✓ | 4 |
| (not reached) Reviews the memo, and returns it if rule 1, 2 or 3 is missed | ✓ |  |  | ✓ | ✓ | 3 |
| (not reached) Writes the minute | ✓ |  | ✓ |  | ✓ | 3 |

## The step to build first

**Checks the covenant history and finds the Q3 2024 breach**: This is a basic database search which can be automated quickly. All the steps that are databases searches are quick wins.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
