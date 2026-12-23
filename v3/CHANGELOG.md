# HekmaHUB v3 - changelog

**Version 3: the working version.** The same screens, against the seeded dataset, with saving.

## What changed from v2, and why

- **A real dataset.** 24 beneficiaries, 37 requests, 24 eligibility records, 19 decisions, 16 service-date
  slots and a seeded audit trail. Every request's dates follow from its state, so an approved request has
  a submission date before its signature, and an expired one has no decision.
- **One place for the words.** The vocabulary (request, payer, member number, service category,
  eligibility reference) comes from the project configuration, not the code.
- **Persistence.** A request raised in the intake screen appears in the list, survives a reload, and
  carries its audit entries. Reset returns the seed.
- **The decision and the checks stay linked.** The checks panel on the eligibility screen and the
  decision on the next screen come from the same record, so the reviewer cannot issue a decision that
  cites checks that were never recorded.
- **The checks.** `node build/check.mjs` drives a browser through the flows end to end: create, validate,
  issue, add a dispute note, reset. Sixteen checks, all passing on the shipped data.

## What a reviewer should look at first

1. Open a request at Eligibility confirmed, read the checks panel, then the decision.
2. Issue a decision and confirm the status moves to Approved on the list.
3. Switch to the provider in the header and confirm the same decision is readable and not editable.
4. Try to issue with an empty decision text, and with the attestation unticked.

## Known limits

- The checks panel is a stand-in: no payer service is called and no document is stored.
- Targets are demo values, not the payer's contractual turnaround.
- The role switch is a demo convenience: it changes who the screen thinks you are, not what you may do.
