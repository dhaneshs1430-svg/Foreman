# Foreman

**Voicemail in. Quoted, scheduled, invoiced job out.**

Foreman is an AI-powered back office for residential renovation contractors. It turns unstructured customer requests and subcontractor invoices into organized jobs, priced quotes, compliant crew assignments, invoice audits, and client updates.

Built around the needs of general contractors coordinating subcontractors across the Kitchener–Waterloo–Cambridge area, Foreman aims to reduce the administrative work that happens between receiving a request and getting a job completed.

## What it does

- **Request intake:** Convert voicemail transcripts, emails, and text messages into structured job records, including scope, urgency, required trades, and missing information.
- **Quoting:** Build itemized quotes from a rate catalog, applying markup and Ontario's 13% HST. Quotes include assumptions so the contractor can see what the price depends on.
- **Crew scheduling:** Match jobs with subcontractors based on trade, availability, WSIB clearance, and liability insurance. Ineligible subcontractors are filtered out with reasons.
- **Invoice auditing:** Read pasted invoice text or uploaded invoice files, match invoices to jobs and subcontractors, and flag discrepancies such as unquoted work, cost overruns, incorrect HST, or expired compliance documents.
- **Client updates:** Draft job-status messages for SMS or email using the current job information.
- **Operations dashboard:** Track the job pipeline, active jobs, leads, crew schedule, compliance alerts, activity, and software spending.

## Getting started

### Open the demo

1. Download or clone this project.
2. Open `Foreman.html` in a modern desktop browser.
3. The standalone demo starts with sample jobs and subcontractor data.

The standalone HTML demo includes an offline, rule-based engine so the main workflow can be explored without connecting an AI service. To enable live Claude-powered processing, add a Claude API key in the app's **Settings**.

> Keep API keys private. Do not publish a copy of the app containing your personal key, and do not use a browser-stored key for a production deployment.

### Full application source

The accompanying source files describe the Next.js application implementation. The source uses Next.js App Router, TypeScript, Tailwind CSS, Zustand for persisted client state, Zod for schema validation, and Claude through stateless API routes.

The source archive provided with this project contains selected application files, rather than a complete standalone installable repository. A full development setup also requires the remaining project files and dependencies (including the package manifest and supporting `lib` modules).

## How it works

Foreman follows one central engineering principle:

**The model reads and recommends; application code validates, filters, and calculates.**

- AI extracts structured information from messy requests and invoices.
- Structured outputs are validated against schemas before they enter the application.
- Quote totals, markup, HST, invoice comparisons, and compliance checks are handled by deterministic application logic.
- Subcontractor eligibility is checked before AI ranking, preventing the model from selecting a subcontractor who fails the required compliance checks.
- Missing information is surfaced for review instead of being silently invented.

For example, a 25% markup is not a 25% profit margin:

`Margin = Markup / (1 + Markup) = 0.25 / 1.25 = 0.20 (20%)`

## Technology

### Standalone demo

- HTML, CSS, and JavaScript
- Browser `localStorage` for demo state and settings
- Offline rule-based processing, with optional live Claude-powered processing

### Application source

- Next.js App Router
- TypeScript
- Tailwind CSS
- Zustand
- Zod
- Anthropic Claude API

## Project files

The source archive includes selected files for the dashboard, job drawer, invoice panel, API routes, invoice audit logic, and shared utilities.

| File | Purpose |
|---|---|
| `Dashboard.tsx` | Main dashboard and job pipeline |
| `JobDrawer.tsx` | Job details, quote, crew, and client update views |
| `InvoicePanel.tsx` | Invoice upload, extraction, and audit workflow |
| `page.tsx` | Next.js home page |
| `route.ts` | Subcontractor assignment API route |
| `mnt_user-data_outputs_foreman_src_app_api_invoice_route.ts` | Invoice extraction API route |
| `mnt_user-data_outputs_foreman_src_app_api_update_route.ts` | Client update drafting API route |
| `audit.ts` | Invoice matching and audit rules |
| `util.ts` | Formatting and API request utilities |
| `Foreman.html` | Standalone interactive demo |

## What's real and what's simulated

The demo supports the core workflow, including job intake, quote calculations, subcontractor screening and scheduling, invoice extraction/auditing, and client-update drafting. The standalone HTML file can use an offline rule-based fallback; live Claude processing requires an API key.

External integrations and delivery actions—such as accounting/calendar integrations and sending SMS or email—are not connected in this demo. Seeded dashboard information, including sample companies, people, jobs, activity, and software-spend figures, is demonstration data. All companies and people shown are fictional.

## Current limitations

- No live QuickBooks or Google Calendar integration.
- SMS and email updates are drafted in the app; delivery is not connected.
- WSIB and insurance information is based on the demo's subcontractor records, not a live external verification service.
- Sample companies, customers, jobs, and financial figures are fictional.
- The supplied source archive is a selected set of files and does not, by itself, include everything needed to install and run the full Next.js project.

## What's next

1. Connect QuickBooks for quote, invoice, and payment workflows.
2. Integrate Google Calendar and real SMS/email delivery.
3. Add live WSIB and insurance verification.
4. Let contractors configure and maintain their own rate catalogs.
5. Test the workflow with working renovation contractors and refine it using their feedback.

---

**Foreman — an AI back office built to help renovation contractors spend less time on administration and more time running jobs.**
