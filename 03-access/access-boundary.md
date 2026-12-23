# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo | To see the existing limits, quarterly interest coverage covenant and breaches. | Gives the history and credit profile |
| Atlas | Priya shah | View of all the accounts and the parent child relationships | Client hierarchy and a chance to estimate the data sanctity |
| Vault | Relationship Managers | Access to view a few clients to understand all the documents they store. | chance to estimate the data sanctity |
| Screen | Northline | Access to view screen files | Understand the case statuses, the clearing process |
| Memo | Ruth | Meeting notes from the last 6 meetings | the intelligence to provide a draft decision based on previous outcomes. |

## System architecture

Map: the starter map

### Before: my process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Read the client's request | Priya | Mail | Nothing | Priya |
| Tell the sponsor what is coming | Priya | Chat | Dana's expectations | Priya |
| Check the client record and legal entity | Priya | Atlas | Nothing | Priya |
| Check the facility and covenants | Priya | Ledger | Nothing | Priya |
| Search Vault for the documents | Priya | Vault | Nothing | Priya |
| Move a misfiled document | Priya | Vault | The folder, which lets Ledger clear the breach flag | Priya |
| Read the Screen status | Priya | Screen | Nothing | Priya |
| Clear or escalate a Screen review | Elena | Northline's tool | The Screen status | Elena |
| Take the client's calls | Priya | Phone | Nothing in the systems | Priya |
| Keep side notes | Priya | Personal notes | Nothing in the systems | Priya |
| Chase missing documents | Priya | Mail | A request to the client | Priya |
| Start from last year's memo | Priya | Memo | Copies old text into the draft | Priya |
| Draft the committee memo | Priya | Memo | A staging draft | Priya, who signs it |
| Review against policy | Elena | Memo | Pass, or return to Priya | Elena |
| Decide and write the minute | Committee, Ruth Pell | Memo | The decision and the minute | Committee |
| Book the new limit | Sam Okonkwo's team | Ledger | The facility limit | Sam Okonkwo |

### Proposed architecture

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
LOG[Audit log of every tool call]
P1[Priya moves the misfiled waiver]
P2[Elena clears or escalates Screen]
P3[Priya chases missing documents]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Sam Okonkwo books the new limit]
R -->|request email text| B1
A -->|atlas.read: legal entity, owner| B2
L -->|ledger.read: limit, covenants, breach flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status and match| B5
B2 -->|legal entity name| B4
B1 -->|amount and use of proceeds| B6
B2 -->|relationship and meeting note| B6
B3 -->|facility history and breaches| B6
B4 -->|documents found and missing| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B6 -->|misfiled waiver path| P1
B6 -->|Screen review flag| P2
B6 -->|list of missing documents| P3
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

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | Yes |
| Names data the tools can't reach, and who to ask for it | Yes |

### What I refined

Added B7 to flag related-party payments, for Elena to review.
Added a column naming the data the tools can't reach and who to ask for it.

### After: my refined architecture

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

### What the architecture shows that my process map did not

A clear understanding of ownership
What additional documents were needed
Where to get those documents 
What happens after the meeting
