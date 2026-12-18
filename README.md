# Titan Checklists — Cleaning Checklists & Quality Control

**Status:** planned · Suite release 3 · Post-MVP P2 · Cleaning only.

A standalone WordPress tool for creating, using and recording practical cleaning checklists. Designed for cleaning teams that want consistent service delivery without adopting a full business management system.


## Titan Zero WordPress plugin suite

**Five independent plugins, one business operating system.** See the [canonical suite specification](https://github.com/Masterleeaus/Titan-Zero/blob/main/docs/WORDPRESS_PLUGIN_SUITE.md) and [suite roadmap #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121).

| Proposed release | Product / repository | Local purpose | Optional hosted workflow |
| --- | --- | --- | --- |
| 1 | [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) | Booking, enquiries, customers, reminders | Enquiry/booking to payment |
| 2 | [Titan Quotes](https://github.com/Masterleeaus/Titan-Quotes) | Cleaning cost calculator, estimate requests | Estimate to three-tier quote |
| 3 | [Titan Checklists](https://github.com/Masterleeaus/Titan-Checklists) | Cleaning checklists, inspections, evidence | Completion to QA/invoice draft |
| 4 | [Titan Money](https://github.com/Masterleeaus/Titan-Money) | Manual invoices and payment tracking | Completion to collected payment |
| 5 | [Titan Safety](https://github.com/Masterleeaus/Titan-Safety) | Reviewed methods, surfaces and SDS reference | Cited knowledge; method planning subject to approval |

All five work independently and permanently locally; no mandatory sibling or Titan account. Optional hosted workflows use one verified site/company binding, bundled versioned connector, native subscription, AI budget, trial ledger and canonical record writers. Scheduling provides direct paid access to native quotes, invoices and payments without installing siblings. Existing Assistant and Team pricing and approval rules remain unchanged. No local trialware, duplicate ledger, AI/RAG/workforce, or sixth required connector. The first plugin and core MVP remain independent release priorities; Safety remains conditional on owner and qualified content approval. See [trial #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113) and [connector #597](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/issues/597).

## Intended local features

- Editable regular domestic, deep clean, bond/end-of-lease and commercial templates with approved task and quality criteria.
- Room/task checklists, required/optional/not-applicable items, scope notes, mobile-friendly completion and printable/PDF-friendly views.
- Staff completion logs, timestamps, exceptions, missing evidence, corrective actions and authorized supervisor/customer acknowledgment.
- Optional private before/after photos with explicit consent, access controls, retention and export. No public exposure by default.
- Versioned templates and job snapshots; historical records remain tied to their original scope.

## Optional Titan Zero connection

Completed-job-to-QA-checklist and invoice-draft trial. Transfer only authorized necessary evidence; native assurance evaluates gaps and proposes rectification or invoice drafts. No automatic quality certification, competency claims, invoice issuance, payment, or duplicate jobs.

## Explicit exclusions

No booking/CRM engine, independent workforce or RAG runtime, financial ledger, unverified safety instructions, automatic staff qualification, or non-cleaning content.

Roadmap owner: [Titan Zero #1123](https://github.com/Masterleeaus/Titan-Zero/issues/1123). Dependencies: #800 assurance, #722 job completion, #631 cleaning competency and #1120 trial. Release after the first two plugins, subject to demonstrated demand and maintenance capacity.

## Platform boundaries

- Free local features work indefinitely without an account, internet connection, licence server, another plugin, AI provider or paid subscription.
- Optional Titan Zero hosted services require explicit informed opt-in and scoped site/company authorization. The shared connector is a bundled GPL-compatible library, not a mandatory sibling plugin. No tracking, automatic installations, remote executable code, public branding links without consent, or local trialware.
- One native Titan Zero identity, subscription, AI budget, trial-run ledger and canonical business record authority. Use internal versioned contracts; public developer API commercialisation is last priority.
- Hosted trials are draft-only and subject to approved funding, run caps, consent and human review. No automatic sending, booking, invoice issuance, payment or autonomy grants. Free local functionality remains unaffected after expiry. Assistant and Team retain their existing commercial and authority rules; single-workflow pricing is not approved.
- Cleaning verticals only; use approved, licensed cleaning knowledge. Do not import unrelated Skilled verticals or duplicate native finance, scheduling, RAG or workforce engines.

## Development and release

This repository is a development project; no installable release or WordPress.org approval is claimed yet. Inspect and reuse compatible existing source with provenance and licence review before building. Use isolated development/test installations, independent review, exact-head CI and a reproducible ZIP. Implement WordPress capability checks, nonces, validation/sanitization, output escaping, prepared SQL, secure media access, accessible UI, privacy export/erasure and explicit uninstall behavior. Test clean/upgrade/uninstall, network-denied standalone use, coexistence and supported WordPress/PHP versions. Document actual compatibility and external service terms before release. GPL-compatible code and dependency assets are required; confirm licence provenance before import.

Directory review is sequential, with the existing bookings/enquiries plugin first. Do not submit incomplete or near-duplicate packages. Review [Plugin Guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/) and [Developer FAQ](https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/).

Work through GitHub issues and the shared Titan Zero project coordination workflow; preserve existing active claims, use independent PR review and do not publish private workspace links or credentials.

## Related projects

- [Titan Zero](https://github.com/Masterleeaus/Titan-Zero) — native business and intelligence authority
- [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) — first Free plugin
- [Shared plugin suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121)
- [Hosted trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120)
- [Cleaning knowledge #1118](https://github.com/Masterleeaus/Titan-Zero/issues/1118)
- [Skilled](https://github.com/Masterleeaus/Skilled) — approved cleaning knowledge donor

Product site: https://titanzero.io · Connected application: https://titanzero.pro

## Product specification and delivery map

Directory-facing title: Titan Checklists — Cleaning Checklists & Quality Control. Proposed tags: cleaning checklist, inspection, quality control, job checklist, cleaning.

- C01 foundation: standalone local checklist/inspection store, role-specific permissions, versioned migration and source audit.
- C02 templates: editable regular, deep, bond and office templates, room/surface task, expected outcome, required/optional/not applicable, evidence requirements, exclusions and approved provenance; freeze versions for completion.
- C03 execution: mobile staff checklist and printable report, assignment, timestamps, completed/not done/N/A with reason, exception notes, progress, interrupted session recovery and concurrent changes; no calendar or CRM.
- C04 QA: private consented before/after media, defect severity, rectification assignment and reinspection, supervisor/customer acknowledgement; distinguish self-reported completion from verified evidence; no safety or competency certification.
- C05 hosted trial: selected completion evidence → native QA gap review, corrective actions and optional invoice draft using existing #722/#800/#684; no issue/payment or duplicate job. One shared completion trial key with Money if same workflow.
- C06 release: privacy, access/retention, accessible mobile and print, network-denied and sibling coexistence; independently useful even without paid trial.

Native source: [job readiness](https://github.com/Masterleeaus/Titan-Zero/blob/main/server/modules/business/job-completion-readiness.mjs), [completion outcome](https://github.com/Masterleeaus/Titan-Zero/blob/main/server/modules/business/job-completion-outcome.mjs), [completion runner](https://github.com/Masterleeaus/Titan-Zero/blob/main/server/workforce/smart-tasks/job-completion-runner.ts), [#722](https://github.com/Masterleeaus/Titan-Zero/issues/722), [#800](https://github.com/Masterleeaus/Titan-Zero/issues/800).

## Five-plugin acquisition contract — 19 December 2026

The suite is Scheduling & Enquiries Manager → Titan Quotes → Titan Checklists → Titan Money → Titan Safety (proposed sequential release order). Each plugin is independently useful and permanently free locally. Scheduling remains the primary release; any customer can upgrade there to the full native Titan Zero plan without installing siblings. No fifth subscription, local trialware, mandatory account, tracking, remote licence or public API dependency.

Use the existing Scheduling [pairing contract](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/CENTRAL-COMPANY-PAIRING.md) and [signed entitlements](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/AI-SERVICES-ENTITLEMENT-AND-DOWNGRADE.md) as the SDK baseline. Proposed shared `titanzero_site_connection` metadata, separate protected credentials, versioned namespaced bundled SDK, migration from verified legacy pairing without forced re-pair, explicit plugin-specific consent and scopes, one canonical company/site identity, one subscription and company-wide trial/budget ledger. No duplicate cron, sync or record writers; uninstall one plugin without disconnecting siblings. Local standalone functions continue after expiry, outage or disconnect; never silently duplicate an uncertain remote write. Native Titan Zero owns connected business records, AI and financial effects. Existing Assistant A$79 BYOK/A$99 managed and Team A$199 BYOK/A$249 managed; both funding modes require an owner-configured monthly company AI budget and per-request domain/field limits; managed additionally requires an approved internal cost ceiling. No fixed included provider-cost allowance is approved. Communications are customer-funded. No new workflow pricing authorized.

Trial design: opt-in genuine hosted service, proposed 10 successful usable drafts per approved workflow after funding and review, atomic reservation, bounded retries, actual provider-cost accounting, no quota reset across sites/plugins for same business, human review/export only; no trial send, issue, booking, payment or autonomy. ROI receipts report actual delivered drafts, separately measured/estimated time savings, potential vs accepted vs collected amounts, no invented ROI. Local feature availability never changes. See [suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121), [trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113), [billing #707](https://github.com/Masterleeaus/Titan-Zero/issues/707) and [admission #1089](https://github.com/Masterleeaus/Titan-Zero/issues/1089).

Track source provenance, test evidence and PRs per issue. Use the Universal Workspace project coordination process (do not publish private URLs). Verify local network-denied, coexistence, uninstall, signed authorization, tenant isolation, privacy, accessibility and WordPress Plugin Check. Sequential submission only after earlier release, owner approval and actual review; no approval implied.
