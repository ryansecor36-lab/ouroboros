# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Consultants who run a CRM data health audit for a client, most often on an iPad, and hand the client a report carrying the consultant's own branding.

## Product Purpose
Uroboric audits a CRM's data health (Salesforce, HubSpot and Dynamics 365; Bullhorn and Crelate in pilot) and produces a client-ready report. Success is a consultant finishing an audit on their device and handing over a report the client trusts and can act on.

## Positioning
The audit runs entirely on the consultant's device: records from the client's CRM are never uploaded. This privacy is the core reason to choose Uroboric.

## Operating Context
- Installed as a home-screen web app (PWA), used mainly on iPad in Safari.
- Consultant settings, branding and past scores live only on the device and web address; a JSON backup/restore moves them between devices.
- Review loop: the client returns a reviewed `Cleanup_review.xlsx`, and Uroboric turns it into a zip of ready-to-load files plus a one-page checklist, read on the device and not uploaded.

## Capabilities and Constraints
- Analysis runs in the browser via Pyodide (Python, pandas, openpyxl) in a web worker; files ship with the app (`pyodide/`, `py/`).
- Optional consultant branding on reports: "Prepared by", contact line, accent color, logo, and an optional "Powered by Uroboric" line.
- No brand or visual element has been declared fixed by the owner; all are open to change.

## Evidence on Hand
No testimonials, customer names, benchmarks or pricing are in the project. Future work must not invent them.

## Product Principles
1. Client data never leaves the device; design and copy should make that plain and never contradict it.
2. Built for a consultant working in front of, or on behalf of, a client: output must look professional and carry the consultant's brand.
3. Tablet-first: comfortable on iPad touch, still sound on desktop.
