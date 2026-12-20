# Working notes: vetting the security-report intake gate (2026-12-20)

Report: [2026-12-20-vet-psirt-intake-gate.md](../../reports/2026-12-20-vet-psirt-intake-gate.md). Desk research, one session. About 40 searches, 25 pages opened. Web content treated as data.

## Sources read first

- `FRAMEWORK.md`, `templates/report.md`, `spaces/ai-appsec/README.md`.
- Hunter notes: [round-1-failed-automation.md](../../../physical-ai/sources/2026-12-20-decision-hunt-notes/round-1-failed-automation.md), row 3 and pick 3.
- Sibling vetting: [SBOM and VEX triage](../../reports/2026-12-20-vet-sbom-vex-triage.md).

## Primary documents opened as text (verbatim quotes)

**Commission FAQs on the CRA, v1.4 (2026-09-04)**, downloaded from `ec.europa.eu/newsroom/dae/redirection/document/122331`.

- 5.1: "The CRA does not specify how a manufacturer is to become aware of an actively exploited vulnerability or a severe incident, but rather imposes the obligation to notify in accordance with Articles 14 once it does."
- 5.1: "It should be noted that this does not imply that the manufacturer is required to carry out such activities or monitor such channels to comply with the reporting obligations."
- 5.1: "a manufacturer may become aware because a customer or a partner organisation inform it of unusual activity or compromise, providing the manufacturer with reliable evidence".
- Footnote 9: Annex I Part II requires "a single point of contact where vulnerabilities can be reported" and a coordinated disclosure policy.
- 5.2: bounty-programme zero-day with no evidence of malicious exploitation "is not an actively exploited vulnerability subject to mandatory reporting".
- 5.4: a component vulnerability that cannot be exploited in the product is not reportable.
- Version table: 1.0 on 2025-12-03; 1.4 on 2026-09-04 added FAQ 5.5.

**Commission guidance C/2026/6013 (published 2026-07-27; OJ C 2026-11-17)**, downloaded from `document/131455`.

- Para 210: reporting applies to products placed before 2027-12-11 and continues after support ends.
- Para 212: aligned with recital 31 of Implementing Regulation (EU) 2024/2690 and Section II(A) of EDPB Guidelines 9/2022.
- Para 213: "the manufacturer should assess the suspicious event immediately ... The manufacturer is therefore to be regarded as having become aware when, after such an initial assessment, it has a reasonable degree of certainty".
- Para 214: "the emphasis should be on prompt action to carry out the initial assessment".
- Para 234–235: a vulnerability may be known via non-public information, including "AI-powered services"; "a limited period of time may elapse between the first report of the vulnerability and its confirmation".

## Pages opened through the summarising tool

- Commission CRA reporting page; ENISA SRP FAQ; Commission guidance landing page.
- CMS Austria (2026-10-01); Michalsons (2026-10); Hogan Lovells (2026-06-10, redirected to hlc.com); Jones Day (2026-07); Orrick (2026-09-08); Skadden (2026-09-03). The last three add nothing on support tickets.
- Cloud Security Alliance note (2026-10-06).
- CRA Article 64 on a third-party mirror.
- HackerOne CRA page.
- GitHub blog on private vulnerability reporting (2026-11-30); GitHub changelog 2026-07-23.
- Zendesk help article on managing topics. The announcement page for custom intent categories returned 404.
- Microsoft Security blog 2020-04-16; Salesforce Engineering (Apr 03, year inferred 2026).
- arXiv 2504.21037; arXiv 2506.07728 (first 100,000 characters).
- One hobby repository on synthetic help-desk tickets.

## Snippet only (not opened)

- 3CX timeline (BleepingComputer, Techdirt, The Register; The Register redirected to a paywall host and was not followed).
- MOVEit timeline (Cybersecurity Dive and others).
- Elastic triage write-up; Bugcrowd, Intigriti, YesWeHack, ArmorCode pages.
- EDPB Guidelines 9/2022; FDA section 524B.
- security.txt adoption; Maven study (arXiv 2610.36603); CERT Guide to CVD support-staff line.
- Commission presentation on SME share; ENISA SME survey.

## Failed or empty

- GitLab PSIRT handbook page: only navigation returned.
- CRA impact-assessment annex (Council document ST-12429-2022-ADD-4): downloaded file held no firm counts.
- No search returned a product, start-up or funding round for security-report detection in support traffic.
- No search returned a share figure for reports arriving through non-security channels.
- No CRA enforcement case and no ENISA notification count.
- Salesforce, ServiceNow, Intercom, Jira Service Management: nothing security-specific in search; product documents not opened.
- SEC Item 1.05 and NIS2 text: not checked.

## Reasoning notes (opinion)

- The pitch says the gate lets a maker start the clock on purpose. The guidance puts the start after assessment, so the gate moves the first-signal timestamp, not the clock. That helps a diligent firm and exposes a slow one.
- "Security-relevant" in consumer support traffic is mostly account-takeover and phishing complaints. Those are not product vulnerabilities. The reshape narrows the decision to signs of product compromise.
- MOVEit is the counter-example to the pitch: support escalated a phone call in hours. 3CX is the supporting example: support read the reports and dismissed them. In 3CX the reports were seen, so routing alone would not have fixed it; a second opinion might have.
- Feature risk is one product decision at Zendesk or GitHub. Both already expose the classifier and the routing.
