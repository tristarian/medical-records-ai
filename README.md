# medical-records-ai

**Medical Evidence — every medication, traced to the page.**
AI-native chart review that shows its source or hands the question to a clinician.

This is the portfolio repo: what the product does, how a reviewer works with it, the
citation rule that governs it, and a summary of its HIPAA design. There is no product
code here — the product repo stays private.

## What it does

- Medical Evidence reads the chart, **scanned pages included**, and pulls every
  medication with its dose, dates and prescriber, each tied to the exact page and quote.
- It checks a medication request against the insurer's written rules and marks each
  **Met**, **Not met** or **Not enough evidence**, with the proof beside it.
- Clinicians accept, correct or reject each fact beside its source page. Sign-in is by
  role, each user sees only their cases, and every action lands in an audit log.
- Built and tested on synthetic records. Fixed-price scope, tested build,
  plain-English handoff.

## The reviewer flow

1. **Sign in by role** — adjuster, clinician or admin. Each user sees only the cases
   assigned to them, with no admin bypass.
2. **Work the facts beside their source** — a clinician accepts, corrects or rejects
   each medication fact beside the page it was quoted from.
3. **Everything is recorded** — every action lands in a tamper-evident audit log.

## The citation rule

> Anything the system can't quote word for word is marked **Unverified** and goes to a
> clinician, never into the record.

The system shows its source or hands the question to a person. It does not guess its
way into the chart.

## HIPAA design summary

The product's [HIPAA technical safeguards document](https://tristarian.com/cases/medical-evidence/hipaa/)
maps the technical features of Medical Evidence to the HIPAA Security Rule technical
safeguards, 45 CFR 164.312 — what the code does, where the code and its test are, and
what the deploying organization still has to do. In its own words:

> It is not a certification. No software is "HIPAA compliant" on its own. Compliance
> belongs to a covered entity or business associate in a specific deployment, and it
> needs a risk analysis, policies, training, and a signed business associate agreement
> (BAA) with every party that handles protected health information (PHI). HHS does not
> certify software.

The design, as the case page states it:

- **Role-based access**: each user sees only the cases assigned to them.
- **Automatic logoff** after 15 minutes of inactivity.
- **Tamper-evident audit log** of every view, edit, download and export.
- **Lockout** after repeated failed sign-ins.
- **Encryption at rest**, with the key in your own key service (AWS KMS) — the code
  contains no key, and with a provider set but no usable key the system fails closed.
- **HTTPS in transit**: the app serves TLS 1.2+ itself or sits behind your TLS proxy.
- **Every fact cited to its source page**; anything uncertain goes to a clinician.

For production: a BAA-covered AI model (Anthropic or AWS Bedrock), set up per client.
The case page's own words: "This build runs on synthetic records only." And the
safeguards document is explicit: "Nothing here has been used with real PHI."

## Screenshots

Reference screens, 1440x900, synthetic case-01.

![Sign-in](screenshots/login.png)

*Sign-in is by role; each user sees only their cases.*

![Adjuster view](screenshots/adjuster.png)

*The adjuster's view: medication requests marked against the insurer's written rules,
with the proof beside each.*

![Clinician view](screenshots/clinician.png)

*The clinician's view: each fact beside its source page — accept, correct or reject.*

## Watch it

Watch the product walk: <https://www.youtube.com/watch?v=5H9ZTQdaPLA>

## What is in this repo

```
screenshots/  the three reference screens (login, adjuster, clinician)
```

No product code: the implementation lives in a private repo. The full case study, with
the HIPAA safeguards document, is at
[tristarian.com/cases/medical-evidence/](https://tristarian.com/cases/medical-evidence/).

---

© Tristarian. All rights reserved.
