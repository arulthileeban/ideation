# A security-report intake gate has no incumbent, but the CRA does not ask for it: the Commission says manufacturers need not monitor these channels, and the 24-hour clock starts after assessment, not on receipt

- **Space:** AI AppSec
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

**Desk research only; no buyer or vendor contact. Scores and the recommendation are opinion and are labelled. Add, reshape and reject calls belong to the repo owner. Working notes: [notes](../sources/2026-12-20-vet-psirt-intake-gate-notes/notes.md).**

## Summary

- **Verdict (opinion): do not add as pitched.** It is the nearest miss of the vetted ideas: no product was found that makes this decision across support, issue and forum traffic [I13–I21]. It fails on the payer, not on an incumbent.
- **The "why now" is weaker than the pitch says.** The Commission's own FAQ says its examples of how a manufacturer becomes aware do "not imply that the manufacturer is required to ... monitor such channels" [I03]. The clock starts only when, "after such an initial assessment", the maker has "a reasonable degree of certainty" of active exploitation [I04].
- **The reportable event is narrow and rare.** Article 14 covers actively exploited vulnerabilities and severe incidents. An ordinary vulnerability report, even a zero-day from a bounty hunter, is not reportable [I05]. Small and micro firms cannot be fined for missing the 24-hour deadline [I06].
- **The pain is real but anecdotal.** 3CX support dismissed a week of customer forum reports as a false positive in 2023 [I22]. No data was found on what share of reports arrive through non-security channels [I25].
- **Substitutes are cheap.** A help-desk admin can add a custom topic and a trigger [I16]; GitHub's issue agents can label by confidence [I17]; large makers build their own [I18–I20]. Lawyers recommend escalation training and a timestamped record, not a tool [I08, I09].

## Question

Can a third party sell a cheap, typed, calibrated model that reads every inbound text item a software or connected-product maker receives (support tickets, bug-tracker and public GitHub issues, forum posts, generic-address email, app-store reviews), decides security-relevant / severity / abstain, and routes hits to the product security incident response team (PSIRT) with a timestamped record?

The idea is pick 3 in the [decision-hunt notes](../../physical-ai/sources/2026-12-20-decision-hunt-notes/round-1-failed-automation.md). Model accuracy is out of scope by instruction. The idea is tested on the problem, the decision, the buyer and the incumbents, against the lessons of sixteen earlier failed vettings. Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). The sibling vetting is [SBOM and VEX triage](2026-12-20-vet-sbom-vex-triage.md).

## Findings

### 1. Method and limits

- One session of desk research: about 40 searches and 25 pages opened.
- Pages were read through a summarising fetch tool, so quotes are short. Two Commission PDFs (the FAQ v1.4 and the guidance C/2026/6013) were downloaded and read as text; quotes from them are verbatim.
- Items seen only in search summaries are marked "snippet" in the Evidence table.
- Not opened: CRA Articles 3, 14 and 64 on EUR-Lex (read via a mirror and via the Commission's quotations), EDPB Guidelines 9/2022, the CRA impact assessment annex with firm counts, The Register's 3CX article (paywall redirect), the GitLab PSIRT handbook body.
- No vendor was asked. "Not found" means not found in this session.

### 2. What the CRA requires, checked against the text

| Point | Finding | Evidence |
|---|---|---|
| Dates and deadlines | **Confirmed.** Since 2026-09-11 manufacturers must send an early warning within 24 hours of becoming aware, a notification within 72 hours, and a final report 14 days after a fix (exploited vulnerability) or one month after the 72-hour notification (severe incident) | I01 |
| Scope of products | All in-scope products, including those placed on the market before 2027-12-11 and those out of support | I04 |
| Reporting platform | ENISA's Single Reporting Platform went live on 2026-09-11; version 1.2.1 on 2026-10-20. Voluntary reporting is not yet built. No notification counts are published. One note says the launch notice describes no API | I02, I10 |
| What starts the clock | The maker "should assess the suspicious event immediately". It has become aware "when, after such an initial assessment, it has a reasonable degree of certainty" that a vulnerability in its product is being actively exploited or a severe incident has compromised the product | I04 |
| Is there a duty to watch support and other channels? | **No.** The FAQ lists customer reports, researchers, threat intelligence and telemetry as ways of becoming aware, then says this "does not imply that the manufacturer is required to carry out such activities or monitor such channels" | I03 |
| What is reportable | "Reliable evidence that a malicious actor has exploited" the vulnerability. A bounty-programme zero-day with no evidence of malicious exploitation "is not an actively exploited vulnerability subject to mandatory reporting" | I05 |
| Does an unread ticket count as awareness? | **Unsettled, leaning no for the unread ticket and yes for the read one.** CMS: a ticket received in business hours that sits over the weekend "may ... already be considered late"; a ticket that arrives out of hours and goes unnoticed does not start the clock "yet"; weekend cover is not mandated. Michalsons: the law does not wait for the CISO or PSIRT to declare the event; "record the evidence and its timing carefully" | I07, I08 |
| Interpretive anchor | The guidance aligns "becoming aware" with the NIS2 implementing regulation and the EDPB breach guidelines | I04 |
| Penalties | Up to EUR 15 million or 2.5% of worldwide turnover for breaching Articles 13 and 14 | I06 |
| Small firms | Article 64(10): fines "shall not apply" to micro and small enterprises for missing the 24-hour early-warning deadline | I06 |
| From 2027-12-11 | Annex I Part II requires a single point of contact for vulnerability reports and a coordinated disclosure policy | I03 |

Reading (opinion):

- **The gate is not required.** The duty is to assess promptly what is brought to the maker's attention, and to report once reasonably certain. No text found requires a maker to scan its queues.
- **The gate is both wanted and feared.** A ticket read by support staff in business hours is plausibly "brought to its attention", so a careful firm wants it in front of the PSIRT fast. But a gate that timestamps every hit also fixes the moment a signal was machine-flagged. If nobody assesses it "immediately", the record works against the maker. A missed ticket with no gate is arguably not awareness; a flagged and ignored ticket is harder to defend.
- **The legal trigger is a small slice of what the gate would flag.** Most hits would be ordinary vulnerability reports and customers saying their account was hacked. Neither starts a CRA clock.

### 3. Other legal hooks

| Regime | Relevance | Evidence |
|---|---|---|
| NIS2 | Applies to essential and important entities' own incidents, not to products. Relevant only because the CRA guidance borrows its awareness concept | I04 |
| GDPR Article 33 | A support ticket can also reveal a personal-data breach with a 72-hour clock. The breach guidelines allow a "short period of investigation" before awareness. Not opened | I11 (snippet) |
| US FDA section 524B | Cyber-device sponsors must submit a plan to "monitor, identify, and address" postmarket vulnerabilities and exploits, including coordinated disclosure. A plan duty at premarket; no 24-hour clock | I12 (snippet) |
| SEC Form 8-K Item 1.05 | Not checked. It concerns the registrant's own material incidents | — |

None of these adds a duty to scan support traffic.

### 4. Who already makes this decision

| Incumbent | What it does on reports hidden in general traffic | Kill? | Evidence |
|---|---|---|---|
| **HackerOne** | "A single, monitored intake point" for reports sent to it; AI-assisted triage of those reports; timestamps and escalations "tied to reporting timelines". An older feature turns mail to a security address into reports. Nothing on support tickets or issues | No | I13 |
| **Bugcrowd, Intigriti, YesWeHack** | AI triage assistants inside their own platforms, on submitted reports | No | I14 (snippet) |
| **GitHub private vulnerability reporting** | A private channel the reporter must choose. 85,520 reports in January–August 2026. No feature that spots a vulnerability posted as a public issue | No | I15 |
| **GitHub agent automations on issues** | Since 2026-07-23 (preview): agents label, type, assign and close issues with a confidence level and a rationale; high-confidence changes apply automatically. Not security-specific. A maintainer can write the rule | **Feature risk** | I17 |
| **Zendesk intelligent triage** | Generative classifier with admin-defined custom topics (formerly intents) usable in triggers and routing; workflows need the Copilot add-on. No built-in security topic was confirmed | **Feature risk** | I16 |
| **Salesforce, ServiceNow, Intercom, Jira Service Management** | Nothing security-specific surfaced in search. Not checked in product documents | Unknown | I21 |
| **ArmorCode CRA package** | Product classification and lifecycle tracking. Nothing on intake from support traffic. Security Compass, Phoenix Security, VulnCheck and Cisco's open tools were not checked | No | I14 (snippet) |
| **In-house builds** | Microsoft: classifier on about 30,000 work items a month since 2020. Salesforce: an agent triaging customer-submitted security findings, report volume up 30% in a year. Elastic: its own agent on bounty reports | Shows large makers build | I18–I20 |
| **Start-ups 2024–2026** | None found. Two hobby repositories with synthetic tickets | No | I21 |

What this settles:

- **No incumbent product makes this decision across channels.** The hunter's claim holds.
- **Each silo already has a configurable classifier.** A PSIRT lead can ask the help-desk admin for a "possible security report" topic and a trigger, and ask a repository admin for an issue automation. That is a rule plus a hosted model the firm already pays for (opinion). It is the same pattern that killed earlier ideas wherever one suite owned the text.
- **The existing channel sellers own the CRA conversation.** HackerOne sells the record and the timeline; law firms sell the process.

### 5. Pain: documented cases and data

| Case or data | What it shows | Evidence |
|---|---|---|
| **3CX, March 2023** | Customers posted endpoint-security detections on the vendor forum from 2023-03-22. Support staff tagged the thread as a likely false positive. The vendor acknowledged the compromise on 2023-03-30 | I22 (snippet) |
| **Progress MOVEit, May 2023** | A customer phoned support on the evening of 2023-05-28. The vendor mobilised, found the zero-day, told customers on 05-30 and published on 05-31. **The support channel worked without any model** | I23 (snippet) |
| **npm issue study, 2025** | Of 10.9 million GitHub issues, 0.13% carried a security tag. The authors' classifier flagged 14.8% as security-related. That figure is a model's output with a broad definition, not confirmed vulnerabilities | I24 |
| **Maven study** | Issue trackers were the most common identifiable reporting channel among transparent fixes (40.76% of 471) | I25 (snippet) |
| **Security contact files** | About 1.25% of the top one million domains publish a security.txt file (2025). Reporters often have no stated security contact | I25 (snippet) |
| **Vulnerability-coordination guidance** | Support staff should know how to forward vulnerability reports; coordinators have been blocked by support desks demanding a customer ID | I25 (snippet) |

Not found:

- Any figure for the share of vulnerability or exploitation reports that first arrive through support, forums or reviews.
- Any enforcement action, anywhere, for missing a report in a support queue.
- Any CRA case at all: the regime is three months old and ENISA publishes no counts [I02].

Reading (opinion): one clear miss (3CX), one clear success (MOVEit), and research on public issue trackers. That supports "this happens". It does not show frequency or cost for a typical maker.

### 6. Buyer

- **Who has a PSIRT.** Larger software, network and device makers. Commission material says more than 99% of hardware manufacturers and software developers in the EU market are small or medium-sized [I26, snippet]. Most have no PSIRT and little inbound volume, and the small ones are exempt from the deadline fine [I06].
- **Who signs.** Unknown. The PSIRT lead wants the signal. The support operations head owns the queue and its data. Legal decides whether systematic scanning helps or hurts. That is three approvals (opinion).
- **Budget line.** None found for "intake monitoring". CRA readiness money is being spent on disclosure platforms, compliance suites and law firms [I13, I14].
- **Count of reachable buyers.** Not found. Estimate (opinion, unsourced): firms that sell into the EU, run a PSIRT and receive more than about 50,000 tickets a year number in the low thousands worldwide, and the largest of them build in-house [I18–I20].

### 7. Inputs and labels

- **Inputs are owned by the maker and reachable by API.** Help desk, tracker, GitHub, forum and store reviews all export. This condition holds.
- **But they sit in four or five systems run by other teams**, and tickets carry customer personal data. Each connector needs its own approval.
- **Labels are thin.** PSIRT-confirmed reports are the right label, but a mid-size maker has tens to hundreds a year, and confirmed exploitation reports are rarer still. Research shows classifiers trained on one project transfer poorly to another [I27].
- **Inputs are attacker-writable.** Anyone can file a ticket or issue. A gate that auto-routes on text can be flooded or steered (opinion). GitHub's own note says agent approvals "are a workflow convenience, not a security control" [I17].
- **Could a free feature kill it?** Partly, per section 4. No vendor ships a security topic by default, so the gap is one product decision wide at Zendesk or GitHub.

### 8. The lessons from earlier failures, applied

| Earlier failure mode | Here |
|---|---|
| An incumbent already makes the decision | **No.** None found |
| The decision is really a rule | **Partly.** "Train support to escalate" plus a help-desk trigger is what lawyers and coordinators recommend [I08, I09, I25] |
| Inputs are perception or locked in another vendor's system | **No.** Text, maker-owned, exportable |
| The payer already wins with existing tools | **Unknown, leaning yes.** MOVEit shows a working manual path [I23]; no maker was found saying it lost |
| The buyer is too small | **Partly.** The firms with the duty are mostly small; the firms with volume build their own [I18–I20, I26] |

### 9. Scorecard (opinion)

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 2 | One documented miss [I22], one documented success without a tool [I23], no share data [I25], reportable events narrow [I05], no duty to monitor [I03] | Medium: primary legal text read; pain evidence is two cases |
| Buyer and budget | 2 | PSIRT leads exist only at larger makers; three approvals; no budget line found; small firms exempt from the deadline fine [I06, I26] | Low: no buyer contacted; firm counts not found |
| Product advantage | 3 | No cross-channel product found [I13–I15, I21]. Offset by configurable classifiers in each silo [I16, I17] and in-house builds [I18–I20] | Medium: absence shown by search only; help-desk vendors beyond Zendesk unchecked |
| Acquisition and distribution | 2 | The CRA conversation is held by disclosure platforms and law firms [I08, I09, I13]. No distinct route found | Low: desk research only |
| Economics | U | No price or cost data gathered | — |
| Feasibility and delivery | 3 | Inputs exportable. Labels thin and non-transferable [I27]; several connectors; attacker-writable input [I17] | Low: accuracy out of scope; integration effort is opinion |
| Repeat demand and expansion | U | No usage evidence | — |
| Founder advantage | U | Not assessed | — |

### 10. Critical risk

**Nobody is obliged to look, and looking creates a record.** The Commission says makers need not monitor these channels [I03], and awareness starts only after assessment [I04]. A gate therefore sells extra diligence, to a buyer whose lawyers may prefer not to timestamp every unassessed signal, and whose help desk can already approximate it with a topic and a trigger [I16].

### 11. Next test, with thresholds set in advance

**Step 1: eight calls with PSIRT or product-security leads** at makers selling into the EU with more than about 50,000 inbound tickets or issues a year. At least four outside the largest technology firms. Ask for past behaviour only:

- In the last 12 months, name each vulnerability or exploitation report that first arrived outside the security channel, and how long it took to reach the PSIRT.
- What changed after 2026-09-11: support training, a help-desk rule, a tool, or nothing.
- Whether legal would allow a system that flags and timestamps every ticket.

Thresholds:

- **Pass:** at least 4 of 8 name a specific report that took more than 24 hours to reach the PSIRT, and at least 3 would grant read access to the support queue for a pilot.
- **Kill:** 1 or fewer can name such a report; or 4 or more say a help-desk rule, topic or support training already covers it; or 3 or more say legal would object to systematic flagging.
- **Cost limit:** two weeks.

**Step 2, only on a pass: a look-back on one maker's last 12 months of tickets and issues.**

- **Pass:** it surfaces at least 3 items the PSIRT confirms as relevant and did not see within 24 hours, at no more than 5 alerts a day.
- **Kill:** anything less.

### 12. Recommendation (opinion; the owner decides)

- **Do not add to POTENTIAL-IDEAS as pitched.** The CRA hook does not carry it: no monitoring duty, a narrow trigger, a fine exemption for small firms, and cheap substitutes.
- **If the owner wants to keep a line open, add it reshaped, and only after step 1 passes.** The reshape:
  - **Decision:** not "security-relevant", but "does this item describe signs of compromise or exploitation of our product" (unknown processes, unexpected outbound traffic, endpoint-security detections on our binaries). That is the 3CX failure and the Article 14 trigger.
  - **Buyer:** mid-size makers of connected products and business software that have a PSIRT of one to five people and a separate support organisation; not small firms, not the largest.
  - **Output:** the assessment record that law firms tell clients to keep (item, time received, time assessed, decision, reason), not a bare alert.
  - **Channels:** start with the support desk and the community forum; leave GitHub issues and app reviews out until asked.
- **Space fit:** the idea is AI used to secure ordinary applications, so it sits inside the [AI AppSec scope](../README.md). No `DECISIONS.md` entry is proposed.

### 13. Check of the hunter's claims

| Claim | Result |
|---|---|
| CRA Article 14 reporting live from 2026-09-11; 24-hour early warning after becoming aware | **Confirmed** [I01, I04] |
| CMS note gives a Friday support-ticket example | **Confirmed, with an omission.** The same note says unnoticed out-of-hours tickets do not start the clock "yet" and that weekend cover is not mandated [I07] |
| The gate lets the maker "start the reporting clock on purpose" | **Corrected.** The clock starts at reasonable certainty after an initial assessment, not at detection, and there is no duty to monitor [I03, I04] |
| Security reports are often misclassified as ordinary bugs (arXiv 2504.21037) | **Weak.** The paper cites this as background from earlier work; it does not measure it, and it covers bug trackers, not support tickets [I27] |
| Microsoft built its own classifier; "date not confirmed" | **Confirmed and dated** 2020-04-16. It reads work items and bugs, not support tickets [I18] |
| Only research classifiers exist; never a product | **Confirmed by search.** No product found. Configurable help-desk and issue classifiers exist [I16, I17, I21] |
| HackerOne and similar cover the disclosure channel, not ordinary queues | **Confirmed** [I13, I14] |
| Small firms are exempt from fines on the 24-hour deadline | **Confirmed.** Article 64(10) [I06] |
| Volume 10^4–10^7 tickets and issues per firm per year | **Unverified.** One data point: Microsoft, about 30,000 work items a month [I18] |
| Help-desk "intent" features are generic | **Corrected.** Zendesk lets admins define custom topics and route on them [I16] |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| I01. Since 2026-09-11 manufacturers must report actively exploited vulnerabilities and severe incidents: early warning within 24 hours of becoming aware, notification within 72 hours, final report 14 days after a corrective measure or one month after the 72-hour notification | [European Commission, CRA reporting](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) | n.d. / 2026-12-20 | Official page, opened via summarising tool |
| I02. ENISA's Single Reporting Platform "has become operational on 11 September 2026"; voluntary reporting is not yet implemented; no notification statistics given; upgraded to version 1.2.1 on 2026-10-20 | [ENISA SRP FAQ](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/frequently-asked-questions); [ENISA SRP page](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp) | n.d. / 2026-12-20 | FAQ opened; version date from search snippet |
| I03. Commission FAQ 5.1: awareness may come from a customer or partner, threat intelligence, researchers, agencies or telemetry; "this does not imply that the manufacturer is required to carry out such activities or monitor such channels to comply with the reporting obligations". Footnote 9: Annex I Part II does require a single point of contact and a coordinated disclosure policy | [Commission FAQs on the CRA, v1.4](https://ec.europa.eu/newsroom/dae/redirection/document/122331) | 2026-09-04 / 2026-12-20 | Primary PDF read as text; Commission services' view, stated as not authoritative |
| I04. Commission guidance paragraphs 210–214: Article 14 applies from 2026-09-11 to all in-scope products, including unsupported ones; the maker "should assess the suspicious event immediately"; it is aware "when, after such an initial assessment, it has a reasonable degree of certainty"; aligned with the NIS2 implementing regulation recital 31 and EDPB Guidelines 9/2022; "the emphasis should be on prompt action" | [Commission guidance C/2026/6013](https://ec.europa.eu/newsroom/dae/redirection/document/131455); [landing page](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation) | 2026-07-27, OJ 2026-11-17 / 2026-12-20 | Primary PDF read as text; non-binding guidance |
| I05. FAQ 5.2: an actively exploited vulnerability needs "reliable evidence that a malicious actor has exploited it"; a bounty-programme zero-day with no evidence of malicious exploitation "is not an actively exploited vulnerability subject to mandatory reporting" | [Commission FAQs on the CRA, v1.4](https://ec.europa.eu/newsroom/dae/redirection/document/122331) | 2026-09-04 / 2026-12-20 | Primary PDF read as text |
| I06. Article 64: fines up to EUR 15 000 000 or 2.5% of worldwide turnover for Articles 13 and 14; paragraph 10: fines "shall not apply" to micro and small enterprises "with regard to any failure to meet the deadline referred to in Article 14(2), point (a), or Article 14(4), point (a)" | [CRA Article 64, third-party mirror](https://www.european-cyber-resilience-act.com/Cyber_Resilience_Act_Article_64.html); [Hogan Lovells](https://www.hlc.com/en/publications/eu-cyber-resilience-act-preparing-for-vulnerability-and-incident-reporting) | 2024-11-20; 2026-06-10 / 2026-12-20 | Mirror of the final text, opened; EUR-Lex not opened |
| I07. CMS: a customer report on Friday 16:30 of unknown processes and data exfiltration can make a Monday notification late; a ticket unresolved over the weekend "may therefore already be considered late"; tickets received outside business hours that go unnoticed do not start the clock "yet"; weekend service is not mandated | [CMS Austria](https://cms.law/en/aut/legal-updates/cra-reporting-obligations-the-24-hour-clock-is-ticking-but-when-does-it-start) | 2026-10-01 / 2026-12-20 | Law-firm opinion, opened |
| I08. Michalsons: the law "does not say that awareness occurs only when the CISO, general counsel or product security team formally declares an event reportable"; a bare allegation to any employee should not automatically count; "record the evidence and its timing carefully"; keep a time-stamped triage record | [Michalsons](https://www.michalsons.com/blog/cra-vulnerability-reporting-24-hour-clock/83233) | 2026-10 (two dates shown) / 2026-12-20 | Law-firm opinion, opened |
| I09. Hogan Lovells: customer report, researcher submission, media article or supplier notice may need immediate assessment but do not automatically start the clock; document when information was first received and why an event was or was not reportable; involve customer support | [Hogan Lovells](https://www.hlc.com/en/publications/eu-cyber-resilience-act-preparing-for-vulnerability-and-incident-reporting) | 2026-06-10 / 2026-12-20 | Law-firm opinion on the March 2026 draft guidance, opened |
| I10. Cloud Security Alliance note: "The trigger is exploitation, not discovery"; the platform launch notice "does not describe an API"; recommends a documented decision process and out-of-hours owners; names no intake vendor; gives no notification counts | [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-cra-article14-reporting-ai-era-20261006-cs/) | 2026-10-06 / 2026-12-20 | Industry-body note, opened |
| I11. EDPB breach guidelines allow "a short period of investigation" to establish whether a breach occurred before the controller is aware | [EDPB Guidelines 9/2022](https://www.edpb.europa.eu/system/files/2022-10/edpb_guidelines_202209_personal_data_breach_notification_targetedupdate_en.pdf) | 2023-03-28 (v2.0) / 2026-12-20 | **Snippet only**, quoted from a consultation reply; guideline text not opened |
| I12. US 21 U.S.C. 360n-2 (section 524B): cyber-device sponsors must submit a plan to "monitor, identify, and address" postmarket vulnerabilities and exploits, including coordinated disclosure; in effect 2023-03-29 | [FDA cybersecurity FAQs](https://www.fda.gov/medical-devices/digital-health-center-excellence/cybersecurity-medical-devices-frequently-asked-questions-faqs) | n.d. / 2026-12-20 | **Snippet only** |
| I13. HackerOne's CRA page offers "a single, monitored intake point", AI-assisted triage of submitted reports, and automation that "captures timestamps, enforces escalations tied to reporting timelines". It does not mention support tickets, GitHub issues or other channels. An older feature routes security-address mail into its inbox | [HackerOne CRA page](https://www.hackerone.com/eu-cyber-resilience-act) | n.d. / 2026-12-20 | Vendor page, opened; email-forwarding feature from search snippet |
| I14. Bugcrowd, Intigriti and YesWeHack describe AI triage assistants inside their platforms; ArmorCode announced CRA product-classification and lifecycle features on 2026-06-16; none mention intake from support traffic | [Intigriti Triage Assist](https://www.intigriti.com/blog/product-updates/how-triage-assist-is-raising-the-bar-in-crowdsourced-security); [Bugcrowd press release](https://www.bugcrowd.com/press-release/bugcrowd-unveils-new-ai-functionality-to-streamline-and-strengthen-security-resilience/); [ArmorCode via Help Net Security](https://helpnetsecurity.com/2026/06/17/armorcode-agentic-ai-platform-cra-capabilities/) | 2025–2026 / 2026-12-20 | **Snippets only**; vendor claims |
| I15. GitHub: 1,891,639 repositories had private vulnerability reporting enabled by end of August 2026 (about 0.9% of eligible); 85,520 reports in January–August 2026, 8.4 times all of 2025; 25.7% accepted, 36.1% closed, 37.6% awaiting triage. No AI detection feature and nothing on public issues | [GitHub blog](https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/) | 2026-11-30 / 2026-12-20 | Vendor data, opened |
| I16. Zendesk intelligent triage: admins create custom topics (renamed from intents on 2026-06-11), up to 500 per CSV import; triggers can use the ticket topic; "Using them in workflows requires the Copilot add-on"; a generative model links messages to Zendesk or custom topics | [Zendesk help](https://support.zendesk.com/hc/en-us/articles/9488233422746-Editing-and-managing-intents) | n.d. / 2026-12-20 | Vendor help page, opened; rename date and model description from search snippets; no security topic confirmed either way |
| I17. GitHub agent automations (public preview): agents label, type, assign and close issues, rate each action high, medium or low confidence, and record a rationale; approvals "are a workflow convenience, not a security control"; no security-report detection described | [GitHub changelog](https://blog.github.com/changelog/2026-07-23-agent-automation-controls-in-github-issues-in-public-preview/) | 2026-07-23 / 2026-12-20 | Vendor changelog, opened |
| I18. Microsoft: about 47,000 developers create nearly 30,000 bugs a month; its model "correctly distinguishes between security and non-security bugs 99 percent of the time"; covers work items in Azure DevOps and GitHub, not support tickets | [Microsoft Security blog](https://www.microsoft.com/en-us/security/blog/2020/04/16/secure-software-development-lifecycle-machine-learning/) | 2020-04-16 / 2026-12-20 | Vendor's own claim, opened; in-house system |
| I19. Salesforce's security team built an agent to triage customer-reported vulnerability findings; report volume rose 30% year on year; "over 90% accuracy in initial triage"; engineers keep the final decision; intake moved from email to a web form | [Salesforce Engineering](https://engineering.salesforce.com/scaling-trust-how-salesforces-security-team-uses-agentforce-to-triage-security-reports-at-speed/) | 2026-04-03 (year inferred) / 2026-12-20 | Vendor blog, opened; in-house system; reports already reach the security team |
| I20. Elastic built its own agent to triage bounty reports; it agrees with human engineers 85% of the time | [Elastic Security Labs](https://www.elastic.co/security-labs/ai-vulnerability-triage-bug-bounty-hackerone) | 2026-08 / 2026-12-20 | **Snippet only** |
| I21. Searches for a product or start-up that detects security reports in support or issue traffic returned none; two personal repositories on synthetic tickets (one states 2,000 "simulated" tickets, 0 stars). Nothing security-specific surfaced for Salesforce, ServiceNow, Intercom or Jira Service Management | [Example repository](https://github.com/KENXTENX/helpdesk-security-triage) | 2026 / 2026-12-20 | Absence of evidence from about eight searches; repository opened; help-desk vendor documents not opened |
| I22. 3CX: customers posted SentinelOne detections on the vendor forum from 2023-03-22; support staff tagged the thread as a potential false positive; the vendor published a security alert on 2023-03-30 | [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-compromise-3cx-desktop-app-in-a-supply-chain-attack/); [The Register](https://www.theregister.com/2023/04/03/3cx_false_positive_supply_chain_attack/) | 2023-03-29; 2023-04-03 / 2026-12-20 | **Snippets only**; secondary press; forum thread not opened |
| I23. Progress: on the evening of 2023-05-28 its MOVEit support team took a customer call about unusual activity; it found the zero-day, told customers on 2023-05-30 and published an advisory on 2023-05-31 | [Cybersecurity Dive timeline](https://cybersecuritydive.com/news/moveit-breach-timeline/687417/) | 2023 / 2026-12-20 | **Snippet only**; vendor's account as reported |
| I24. Of 10,907,467 GitHub issues across 37,278 npm repositories, 0.13% carry a security tag; the authors' classifier flagged 1,617,738 (14.8%) as security-related; 57% of those lack the word "security"; classifier accuracy 94% on a validation split | [arXiv 2506.07728](https://arxiv.org/html/2506.07728v1) | 2025-06-09 / 2026-12-20 | Academic preprint, first 100,000 characters read; the 14.8% is a model estimate with a broad definition |
| I25. Maven study: issue trackers are the most common identifiable reporting channel among transparent fixes (192 of 471). About 1.25% of the top one million domains host a security.txt file. CERT/CC guide: tech support staff should know how to forward vulnerability reports; support desks have blocked coordinators. No figure found for the share of reports arriving through non-security channels | [arXiv 2610.36603](https://arxiv.org/pdf/2610.36603); [URIports](https://www.uriports.com/blog/security-txt-in-2025/); [CERT Guide to CVD](https://certcc.github.io/CERT-Guide-to-CVD/) | 2026-10; 2025; n.d. / 2026-12-20 | **Snippets only**; the share figure is a gap, not a finding |
| I26. Commission presentation: more than 99% of hardware manufacturers and software developers in the EU market are small or medium-sized. ENISA's 2026 survey of 194 smaller firms found 13% with a good understanding of documentation duties | [Commission presentation](https://european-digital-innovation-hubs.ec.europa.eu/sites/default/files/inline-files/Cyber-Resilience-Act.pdf); [ENISA survey](https://www.enisa.europa.eu/topics/awareness-and-cyber-hygiene/sme-cyber-resilience-act-survey) | 2023-07; 2026 / 2026-12-20 | **Snippets only**; impact-assessment firm counts not found |
| I27. Security-bug-report prediction on five tracker datasets: misclassification of security reports is cited from earlier work, not measured; cross-project scores are low (average G-measure 0.29–0.35 from one external project, 0.38–0.62 from several) | [arXiv 2504.21037](https://arxiv.org/html/2504.21037v1) | 2025-04-28 / 2026-12-20 | Academic preprint, opened; bug trackers only |

## Implications

- The gap is real at the product level and empty at the mandate level. An idea of this shape needs a buyer who has already been burned, not a regulation.
- For this space, the PSIRT buyer keeps recurring. Two questions belong in any PSIRT interview already planned: where the last exploitation signal first arrived, and what legal says about recording unassessed signals.
- The hunter's pattern holds in a weaker form: the decision sits between systems, but each system now ships a configurable classifier, so "between systems" is a thinner moat than it was.

## Open questions

- What share of exploitation and vulnerability reports first arrive outside the security channel at a typical mid-size maker?
- Will market-surveillance authorities treat an unread support ticket as awareness? No case exists yet.
- Do Salesforce, ServiceNow, Intercom or Atlassian ship or plan a security-report topic?
- How many EU-selling makers run a PSIRT at all?
- Does ENISA plan an API or publish notification counts?
