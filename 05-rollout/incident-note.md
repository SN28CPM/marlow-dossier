# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

At 9:04:02 when the go live run triggered the steps, Step 4 - " Ask for Screen status " ( a Northline system)  failed as it did not respond within the defined 30 seconds.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:40 Found where it fails: the Screen call gets no answer, since midnight.
- 10:42 Triage call: Fix today.
- 10:45 Holding message to Priya.
- 11:12 Messaged Elena with the evidence.
- 12:07 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 12:37 Marlow IT points the pilot at the v3 feed.
- 12:55 Re-drafted every file from the outage window (six files).
- 13:02 Priya confirms the re-drafted queue.

## What we first thought

Northline's Screen is not answering as the response time is greater than 30 seconds after the Sunday update.

## Triage

Fix today. Why: Can be fixed today and addressed in the Thursday meeting.

## Who it affected

All 6 files, drafted between 00:02 and 09:04. What did not happen: the drafts did not show the real Screen status, as there was no input from Screen (Northline's system). Every draft said Screen review instead.

## What we did and what happens next

On Friday, Northline told us that the v2 feed would be switched off at midnight on Sunday and replaced by v3. After IT corrected the endpoint address, I applied the changes needed for the v3 feed. At 13:00, Priya confirmed that Kestrel was clear. At 13:02, she confirmed that Elena will handle the Harbor review and that the system is working as expected. Going forward, we will add an automatic notification for any changes made within the pilot workflow. These notifications will go to the project team at first and will be routed to Sam Okonkwo from the day of handoff. Additionally we will do a pre check run after any changes.

## When you will hear from us again

I will update you by 6 PM.
