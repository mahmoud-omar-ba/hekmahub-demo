# HekmaHUB v2 - changelog

**Version 2: the functional requirements.** Every screen, every state, every rule. Nothing is saved.

## What changed from v1, and why

- **Member search and registration.** A request names a beneficiary who is usually already known to the
  payer. Search comes first, registration second, because a duplicate member record is the most expensive
  error in this domain: it splits a history and it can pay a claim twice.
- **The eight request states.** v1 showed three. A request waits for information, is checked for
  eligibility, goes to a reviewer, and can be rejected or expire. Each state has an owner and an action,
  so the list answers "what is waiting on me".
- **The service date.** The provider needs an answer before a date, so the request carries the date the
  service happens. It drives the target on the list.
- **Member checks before a service that needs medical review.** Policy number, identity, whether another
  payer is primary, and whether the provider is in network. Without them the request is held. This is
  what stops the platform from approving cover that the policy does not carry.
- **Escalated cases.** A check that finds a second policy or an exclusion cannot be signed off silently:
  the reviewer records who was told and how.
- **Dispute notes instead of edits.** An issued decision is read-only. What follows is a note with a name
  and a time.
- **Roles.** A provider raises requests and reads decisions. An officer confirms information and
  eligibility. A reviewer drafts and issues. An administrator does neither.

## What is still missing

Nothing is saved. Every screen resets on reload and the numbers are sample values. Version 3 runs the
same screens against the dataset, saves changes, and writes the audit trail.
