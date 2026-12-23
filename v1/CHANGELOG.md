# HekmaHUB v1 - changelog

**Version 1: the proposed model.** Static screens, no data, no saving.

## What this version contains

- Three screens: request intake, requests and eligibility, decision and release.
- One record per beneficiary, one request per service, one decision per request.
- The decision keeps three things apart: the checks that were run, what they found, and the decision itself.
- A signature is what releases the approval to the provider and the payer. Before it, the decision is a draft.

## Why this shape

Three parties have to agree on the same facts, and today each keeps its own copy. Version 1 puts the
facts in one place: the provider raises the request, the platform runs the checks, the reviewer decides,
and all three read the same decision. The checks are shown as a list rather than a sentence, because a
dispute is almost always about which check was run and against which policy.

## What it leaves out

- Member search and registration.
- The eight states a request passes through, and who may move it.
- Validation, empty states and error handling.
- Escalated cases, dispute notes, and the audit trail.

Version 2 specifies all of it. Version 3 makes it work against a seeded dataset.
