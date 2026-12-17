# Signatures and Selection and Signing (2.0)

Purpose: how signatures, signer roles and initials work in Document Builder 2.0, and how to configure the Selection and Signing widget (packages, upgrades, payment terms) including its limits.

## Signatures and signer roles

- Signer roles (`data-signer-role`): `Customer`, `Customer2`, `Customer3` (the homeowner contacts on the job), `CustomerRep` (Salesman / Customer Rep), `JobEstimator` (Job Rep / Estimator) or `None`. Set it at creation (`L.sig(p,'Customer')`), then select the signature and confirm the right panel shows the role (an unknown value shows "Select…").
- Roles map to people attached to the job. A **foreman, crew lead or subcontractor** usually isn't one of them: that is setup question 5. Don't guess; for example the Job Estimator role works if that person is set as the job's estimator in Leap.
- The signature **includes its own Signature Date**; no separate date field.
- **Centering:** the signature element is full width with a fixed 230px box inside, so `margin:auto` or a width on the signature itself doesn't center it in Preview. `L.sig` wraps it in an auto-width inline-block section inside a centered cell. Check it in Preview.
- **Printed name:** put the matching smart field (`CUSTOMER_NAME`, `CUSTOMER_REP` or `JOB_ESTIMATOR_FULL_NAME`) beside the signature on the same line for the homeowner, and on its own line for the rep.
- **Initials:** `leap-initials`.

## Selection and Signing (the auth widget)

Drag it from **Build Tools ▸ Job Data** onto a **blank page**, after all Worksheet Pricing pages exist (it links to every worksheet already in the document). It locks its page, so put notes and color selections on a page before it.

Select the widget; the right panel has three **Edit** buttons that open its settings:
- **Pricing & Options:**
  - Mode: Links to Worksheet totals (default) or Define Pricing manually.
  - Selection: Single Select (radio) or Multi Select.
  - Upgrades toggle: each upgrade needs a label; prices can stay blank for the rep. Adding a row scrolls the modal, so take a screenshot before clicking the next field.
  - Summary Rows; Payment Terms (Down Payment $/% or a Payment Schedule; Leap Pay online payment is checked by default).
  - Estimated Total color.
- **Signing:** Section Heading; 1 or 2 signatures (the second signer is *Customer Rep* or *Job Estimator*, not a second homeowner); Acceptance Checkbox; Signing Terms (300-character limit).
- **Section Labels:** rename the "Proposal Options", "Upgrades" and "Summary" headings. Other labels (Primary Total, Job Price, Balance) can't be renamed.

Click **Apply**. The settings are stored in the widget's `data-config` attribute: read it to verify, but change settings through the modal only.

### Limits
- Summary rows can only sit between Primary Total and Job Price, and they always change Job Price. There's no line below Job Price, and no fee that applies only when the homeowner pays by card. For cash vs card pricing use a table with an Include column (`tables-and-pricing.md`) and keep Selection and Signing for signing.
- Turning on Payment Terms adds a "Financing options" box tied to the account's **Settings ▸ Financing ▸ Consumer Financing**. If the user's company doesn't offer financing, they turn it off there.
- On a job, the rep can't select the package, so totals show **REFERENCE.00** until the homeowner selects on their page. **Test Calculation** in the job's Configure Selection and Signing panel previews the homeowner's view, lets you tick a package and upgrades and shows the Estimated Total without affecting the homeowner's experience; **Back To Edit** returns (`preview-and-job-test.md`).
- Package prices come from the worksheet's **selling price**. A worksheet built from a worksheet template with no prices (or with Enable Selling Price off in its gear menu) shows **REFERENCE.00**.
- Include-table totals don't add to its Estimated Total.
- With tiers, see `good-better-best.md`.
