# From Meeting Transcript to RAID Log: An AI Workflow With a Human Gate

*By Sangeeth H Packiyarajah*

As a Project Manager, I stopped building RAID logs the traditional way.

You know the routine: run the meeting, take rough notes, then try to remember later who raised what, and whether it was a risk, an issue or just a passing comment. By the time the log was updated, some of the detail was gone.

For a while now, I've let AI do the first pass. I give it the transcript, it drafts the log, and I challenge it.

And it needs challenging. AI can invent an owner, turn a suggestion into a commitment, or miss the risk nobody said out loud. So it does the extraction, and the judgment stays with me.

## The workflow

```mermaid
flowchart LR
  A[Get consent and record] --> B[Remove sensitive data]
  B --> C[Run extraction prompt]
  C --> D{PM review}
  D -- Fails --> C
  D -- Passes --> E[Confirm with owners]
  E --> F[Update RAID log]
```

## Before you start

- Tell attendees the meeting is being transcribed, and follow your consent rules.
- Use only an AI tool your organisation has approved for this data.
- Remove names of clients, personal information, credentials and commercial terms where required.

## The prompt

```text
You are assisting a project manager. Extract a RAID log from the meeting transcript below.

Definitions:
- Risk: something uncertain that may affect the project.
- Assumption: something treated as true but not yet verified.
- Issue: a problem happening now.
- Dependency: something we need from another task, team or vendor.

Rules:
1. Use only what the transcript supports. Do not invent owners, dates or ratings.
2. Write "TBC" for anything not stated.
3. Quote a short piece of evidence for every item.
4. Mark each item "Stated" or "Inferred".
5. List decisions and actions separately from the RAID items.
6. End with questions I should ask to close the gaps.

Output tables: ID, Type, Description, Impact, Owner, Due, Evidence, Stated/Inferred.

Meeting date: [date]
Transcript:
"""
[paste transcript]
"""
```

## Worked example (fictional)

### Transcript, 12 January

> **Priya:** The firewall change still isn't approved, so we can't test connectivity today.
>
> **Marco:** I'll chase the security team by Thursday.
>
> **Dana:** The vendor hasn't confirmed their cutover engineer. If they can't, the date is at risk.
>
> **Priya:** I'm assuming the current backup covers the file server.
>
> **Marco:** We need the DNS update from the client before cutover.
>
> **Dana:** Agreed, we keep the pilot to ten users.

### Output

| ID | Type | Description | Impact | Owner | Due | Evidence | Basis |
|---|---|---|---|---|---|---|---|
| R1 | Risk | Vendor cutover engineer unconfirmed | Cutover date | TBC | TBC | "the date is at risk" | Stated |
| A1 | Assumption | Current backup covers the file server | Data recovery | TBC | TBC | "I'm assuming" | Stated |
| I1 | Issue | Firewall change not approved | Connectivity testing blocked | Marco | Thursday (to chase) | "still isn't approved" | Stated |
| D1 | Dependency | DNS update from client | Cutover | TBC | Before cutover | "before cutover" | Stated |

**Decision:** Keep the pilot to ten users.

**Action:** Marco to chase the security team by Thursday.

**Open questions:** Who owns the vendor confirmation? Who will test the backup restore? When is the DNS update due?

## The PM review gate

Do not publish the log until you can answer yes to each:

- [ ] Does every item trace back to something said?
- [ ] Are risks (might happen) separated from issues (happening now)?
- [ ] Are suggestions kept apart from commitments?
- [ ] Has each owner accepted their item?
- [ ] Did I add what was *not* said, such as rollback, resourcing or approvals?
- [ ] Did I set likelihood and impact myself?
- [ ] Did I merge duplicates with the existing log?

## Where it fails

| Failure | Fix |
|---|---|
| Invented owners or dates | Require "TBC" and check the evidence |
| Sarcasm or speculation read as fact | Verify with the speaker |
| Wrong speaker names | Correct the transcript first |
| Long meetings lose items | Process in sections, then merge |
| Silent risks are missed | Run your own risk checklist |

## Measure it

For your next five meetings, record the minutes spent manually and with this workflow (including review), items you corrected, and items the AI missed. Keep the workflow only if the numbers justify it.

---

*The example above is illustrative and contains no client data.*
