# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Written for the decomposition in `02-workflow/decomposition.md`. No sixth tool.

Replace every blank. Commit this file with the message `Write the access boundary.`

The only tools are in `marlow/tools.md`.

## AI type for each automated step

Take every step you marked automate in `02-workflow/decomposition.md`, and choose the simplest type that works:

- **Deterministic:** code or rules. One right answer, and the same input always gives the same output.
- **Single model step:** one bounded reading or writing task, inside a fixed sequence of steps.
- **Agentic:** the model decides which tools to call, and in what order.

If the order of steps can be written down in advance, it is not agentic.

| Step you automated | Deterministic, single model step, or agentic | Why |
|---|---|---|
| _____ | _____ | _____ |
| _____ | _____ | _____ |
| _____ | _____ | _____ |

## Four questions

1. **Untrusted content.** What may be quoted, and what is not an order?
   - _____
2. **Actions, and whose identity.** Who is the actor on the draft, and who is accountable for anything that leaves staging?
   - _____
3. **Blast radius.** What can a wrong draft change before a person sees it?
   - _____
4. **Observability.** What does the trace have to show?
   - _____

## Tools

Allowed: _____

Refused: _____

## Egress

Outbound goes only to: _____

## Off switch

Who turns the draft off the same day, without the model agreeing: _____

What the relationship manager does that hour: _____

## Signers

| Decision | Signs | Does not sign |
|---|---|---|
| Screen, and the policy holes | _____ | _____ |
| The off switch | _____ | _____ |
| The spend | _____ | _____ |

## Proposed system architecture

| Block | From process-map step | Input | One job | Output | Type | Client system | Data the tools can't reach, and who to ask |
|---|---|---|---|---|---|---|---|
| B1 Read the request | Read the client's request | Request email text, pasted in. There is no mail tool. | Pull out the requested amount, the use of proceeds and who is paid | Amount, use of proceeds, named payees and related parties | Workflow with a model step | None | Whether the email is complete and true: ask Priya Shah, who confirms with Marcus Adeyemi |
| B2 Check the client record | Check the client record and legal entity | Client id | Read the Atlas record | Legal entity as Atlas spells it, owner, last meeting note | Deterministic | Atlas, `atlas.read` | `atlas.read` does not return the former name Harbor Logistics or the subsidiary Harbor Components Ltd: ask Priya Shah, Atlas holder |
| B3 Check the facility | Check the facility and covenants | Facility id | Read the Ledger facility | Limit, balance, covenant history, open breach flags | Deterministic | Ledger, `ledger.read` | Whether the 2024 waiver exists: ask the Relationship Managers, Vault. Whether the committee approved: ask Ruth Pell, Memo. Ask Sam Okonkwo, Ledger, about anything booked outside the pilot |
| B4 Check the documents | Search Vault for the documents | Client id, required document types, legal entity from B2 | Look up each required document and compare its folder with the legal entity | For each document: its path, whether it is in the right folder, or that it is missing | Deterministic | Vault, `vault.lookup` | What a document says, and the Harbor Components accounts, which are not in Vault: ask the Relationship Managers, Vault, who request them from the client |
| B5 Read the Screen status | Read the Screen status | Client id | Read the Screen status and quote it exactly | clear, review or block, plus the match string | Deterministic | Screen, `screen.status` | Northline's case detail and reasoning on NS-4491: ask Northline, through Elena Voss |
| B6 Draft the committee memo | Draft the committee memo | Outputs of B1 to B5 and B7 | Write the six-part pack as a staging draft, with the gaps shown | Staging draft in `Memo/CL-7781/draft/`, plus a gap list | Workflow with a model step | Memo, `memo.draft`, the only write | The recommendation: ask Priya Shah. The committee minute: ask Ruth Pell, Memo |
| B7 Check related-party payments | Read the client's request | Named payees and related parties from B1 | Flag any payment over $250,000 to a company in which a director owns 30% or more, as in policy rule 3 | A related-party flag with the person, the company and the amount, or no flag | Deterministic | None | Ownership stakes are in no system, and Atlas does not know about Ortega Freight: ask Priya Shah, who confirms with Marcus Adeyemi |

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, held by Priya Shah]
L[Ledger, held by Sam Okonkwo]
V[Vault, filed by Relationship Managers]
S[Screen, held by Northline]
M[Memo, held by Ruth Pell]
B1[Read the request, AI]
B2[Check the client record, code]
B3[Check the facility, code]
B4[Check the documents, code]
B5[Read the Screen status, code]
B6[Draft the committee memo, AI]
B7[Check related-party payments, code]
LOG[Audit log of every tool call]
P1[Priya moves the misfiled waiver]
P2[Elena clears or escalates Screen]
P3[Priya chases missing documents]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Sam Okonkwo books the new limit]
P8[Elena reviews the related-party payment]
R -->|request email text| B1
A -->|atlas.read: legal entity, owner| B2
L -->|ledger.read: limit, covenants, breach flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status and match| B5
B2 -->|legal entity name| B4
B1 -->|payees and ownership stakes| B7
B1 -->|amount and use of proceeds| B6
B2 -->|relationship and meeting note| B6
B3 -->|facility history and breaches| B6
B4 -->|documents found and missing| B6
B5 -->|quoted Screen status| B6
B7 -->|related-party flag| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B6 -->|misfiled waiver path| P1
B6 -->|Screen review flag| P2
B6 -->|list of missing documents| P3
B6 -->|related-party payment flag| P8
M -->|staging draft| P4
P4 -->|signed memo| P5
P5 -.->|returned memo| P4
P5 -->|memo cleared for committee| P6
P6 -.->|committee minute| M
M -->|filed minute| P7
P1 -.->|waiver in right folder| V
P2 -.->|cleared or escalated status| S
P7 -.->|new facility limit| L
```
