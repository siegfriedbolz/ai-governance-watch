---
title: Changelog
description: Running history of every change to the watched-standards library, newest first.
keywords: "AI standards changelog, AI governance updates, EU AI Act updates 2026, NIST AI RMF updates, ISO 42001 updates, DORA updates, CETS 225 status, AI regulation timeline"
---

# Changelog

Every change to a watched standard lands here, newest first. Entries are
generated from the merged pull requests that update the
[reference pages](index.md), so this log doubles as the library's audit trail.

Severity follows the project rubric: **`version_bump`** (new edition/revision),
**`substantive`** (changed definition, new control, changed threshold), and
**`editorial`** (normally suppressed; surfaced only when notable).

---

## 2026-12-29 — BSI: the AI audit architecture A5 is final (version 1.0)

**`substantive`** for the NIST ITL page, as an addition without re-observation; no other page was touched

- **[NIST ITL landscape](reference_nist_itl_landscape.md#audit-relevant-anchors)** — the BSI's
  [AI Audit and Assurance Assessment Architecture (A5)](https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Kuenstliche-Intelligenz/A5/A5_node.html)
  is available in version 1.0 (documents dated 11 December 2026, [press release](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261223_KI_A5-Major-Release.html)
  of 23 December). It replaces the community draft v0.9 on the page. The [guide](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/KI/A5/A5_Leitfaden.pdf?__blob=publicationFile&v=3),
  the [audit methodology](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/KI/A5/A5-Pruefmethodik.pdf?__blob=publicationFile&v=5),
  the [base module](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/KI/A5/A5_Horizontales-Trustworthiness-Basismodul.pdf?__blob=publicationFile&v=6)
  and the [cloud module](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/KI/A5/A5_Betriebsmodul-Cloud-Infrastruktur.pdf?__blob=publicationFile&v=6) are read in full.
  The base module has 53 criteria (draft: 55), the cloud module two (draft: one); the period of a Type 2 report should cover at least six months (draft: three).
  An A5 audit replaces neither an ISO/IEC 42001 certification nor a conformity assessment that the EU AI Act may require. Modules for LLM-based agents
  and generative AI, among others, are in preparation and not yet published.

---

## 2026-12-28 — DORA: EBA Guidelines on non-ICT services, register of information, NIS 2 and payment services; GDPR: AI training, smart glasses and Reg. (EU) 2025/2518; EU AI Act: Art. 77, dated mandates and Art. 5

**`substantive`** corrections and additions to the [DORA](reference_dora.md#audit-relevant-anchors), [GDPR](reference_gdpr.md#guidance-and-case-law-edpb-and-cjeu) and [EU AI Act](reference_eu_ai_act.md#audit-relevant-anchors) pages,
and additions to the CRA, UK and Council of Europe pages, all without re-observation. Where a state is given with a date, it was read on that day.

**DORA — corrected.** The [EBA Guidelines (EBA/GL/2026/09)](https://www.eba.europa.eu/sites/default/files/2026-09/dc9ccbb3-79b9-493d-b693-c21adeffbcc9/Final%20report%20on%20GL%20on%20third-party%20risk%20management.pdf)
cover non-ICT services. The recommendation to take a holistic approach to ICT and non-ICT risks does not extend them to ICT services covered by DORA. The page now explains whom the Guidelines address,
how to assess mixed services, when to document ICT subcontractors and exit strategies, and why combining the registers is optional. For arrangements supporting critical or important functions,
financial entities should inform their competent authority if review and documentation remain incomplete two years after the Guidelines start to apply. As of 27 December 2026, the
[EBA register](https://www.eba.europa.eu/activities/single-rulebook/regulatory-activities/internal-governance/guidelines-third-party-risk-management?version=2026#activity-versions)
listed them as final and awaiting translation, with no application date yet specified. The page also corrects its shorthand on threat-led penetration testing: the test is required at least every 3 years,
unless the authority requests a lower or higher frequency, of the financial entities that their competent authority identifies (Art. 26(1) and (8) DORA), not of “significant entities”; the [glossary](glossary.md) entry and the tooltips on TLPT follow.
The checklist items on exit strategies and ICT concentration risk now follow Arts. 28(4)(c), 28(8) and 29(1).

**DORA — register of information and NIS 2.** Three new anchors. The first covers the register of information: Art. 28(3) DORA, the standard templates of
[Implementing Regulation (EU) 2024/2956](https://data.europa.eu/eli/reg_impl/2024/2956/oj) with the [corrigendum of 19 September 2025](https://data.europa.eu/eli/reg_impl/2024/2956/corrigendum/2025-09-19/oj),
and the annual reporting of the registers to the ESAs under Decision ESA 2024 22 — by 31 March, with the reference date of 31 December of the preceding year. It also names the technical package: on 27 December 2026 the EBA’s
[Reporting Time Traveller](https://www.eba.europa.eu/reporting-time-traveller/reporting-by-name?name=5561) listed the DORA module of reporting framework release 4.0 as current. The
[page of release 4.2](https://www.eba.europa.eu/risk-and-data-analysis/reporting-frameworks/reporting-framework-42) had announced a DORA version for release 4.3; the release notes of
[release 4.3](https://www.eba.europa.eu/risk-and-data-analysis/reporting/reporting-frameworks/reporting-framework-43) and [release 4.4](https://www.eba.europa.eu/risk-and-data-analysis/reporting/reporting-frameworks/reporting-framework-4.4) name no DORA module among the modules of those releases.
The DPM database of the draft release 4.4.1 holds a DORA version from release 4.2 with the first reference date 31 March 2026, which the page of release 4.2 says will not be applied. According to Germany’s
[BaFin](https://www.bafin.de/DE/unternehmen-maerkte/aufsicht/alle-unternehmen/it-cybersicherheit/register-anzeigepflichten/register-anzeigepflichten_node.html), no taxonomy changes are planned for the 2027 submission cycle; Luxembourg’s
[CSSF](https://www.cssf.lu/fr/2026/12/dora-delai-de-soumission-du-registre-dinformation-portail-edesk-ouvert-a-partir-du-18-janvier-2027/) says that the ESAs’ validation checks have not changed.
The second anchor sets out the relationship to the [NIS 2 Directive](https://data.europa.eu/eli/dir/2022/2555/oj): for financial entities DORA is the sector-specific act under Art. 4 of the Directive, while an ICT provider can itself be
an essential or important entity under it. The third covers that provider side: [Implementing Regulation (EU) 2024/2690](https://data.europa.eu/eli/reg_impl/2024/2690/oj) sets the risk-management requirements of Art. 21(2) of the Directive
and the criteria for significant incidents for cloud, data-centre and managed service providers, among others — including a supply chain security policy, a registry of direct suppliers and a cryptographic agility approach, where appropriate.
Also new: the information flows between the DORA and NIS 2 authorities (Art. 19 DORA, Art. 13(5) of the Directive) and the review of the Directive due by 17 October 2027 (Art. 40).

**DORA — dated mandates and their outcomes.** The page now lists the provisions of DORA that set a date: the regulatory technical standards on subcontracting ([Delegated Regulation (EU) 2025/532](https://data.europa.eu/eli/reg_del/2025/532/oj)),
with the article of the ESAs’ draft on the chain of subcontractors that is not in the adopted text because the Commission considered it outside the mandate of Art. 30(5); the ESAs’ Joint Guidelines on estimating the aggregated annual costs and losses
of major ICT-related incidents (JC/GL/2024/34) and on oversight cooperation (JC/GL/2024/36); the ESAs’ report of 17 January 2025 on a single EU Hub for incident reports (Art. 21); the Commission’s report COM(2023) 365, whose section 3.2 answers
Art. 58(2) on payment systems and finds their inclusion premature at this stage; and the review clause of Art. 58 (Commission review by 17 January 2028; on statutory auditors and audit firms, Art. 58(3), the Commission’s letter of 9 January 2026
defers the question to the review of DORA scheduled for 2028). The recurring duties of the ESAs without a calendar date are listed too (Arts. 22(2), 31(9), 32(9) and 44(2)). Two checklist items were added.

**DORA — payment services package and AI.** The European Parliament approved the Council’s positions at first reading (adopted on 29 October 2026) on 15 December 2026 without amendments, so the Payment Services Regulation and Directive are adopted;
neither was in the Official Journal on 28 December 2026. DORA is not among the acts they amend. Under each, the Commission shall submit a report on its scope, with regard in particular to payment systems, payment schemes and technical service providers,
by three years from its entry into force. A new anchor covers the [Directive](https://publications.europa.eu/resource/cellar/a88cc6dd-d982-11f1-8501-01aa75ed71a1.0006.03/DOC_1), read in the wording of the Council’s position:
Member States shall ensure that an applicant payment institution describes, with reference to DORA, its arrangements for the use of ICT services, its incident reporting and its ICT business continuity,
and shall require institutions that are already authorised to submit the information needed to assess these points by 27 months from the Directive’s entry into force, with a derogation where the
competent authorities have evidence of compliance. The page also adds the [European Parliament’s resolution of 25 November 2025 on AI in the financial sector](https://eur-lex.europa.eu/eli/C/2026/1701/oj/eng) — not law —, which requests an assessment of whether
DORA’s exit strategies can be applied to AI models hosted by third-party providers, and incident figures from the EBA’s
[Risk Assessment Report of November 2026](https://www.eba.europa.eu/sites/default/files/2026-11/828f300c-6a34-45c0-bbad-82ea626bf8fa/Risk%20Assessment%20Report%20-%20Autumn%202026_0.pdf): nearly 5 500 major ICT-related incidents from financial entities
reported to the EBA between January 2025 and the end of September 2026, over 4 000 of them by banks.

**GDPR — AI training with public posts.** Two German judgments on Meta’s use of public Facebook and Instagram posts for AI training, both given in interim proceedings and neither a ruling in main proceedings. The
[Higher Regional Court of Cologne](https://nrwe.justiz.nrw.de/olgs/koeln/j2025/15_UKl_2_25_Urteil_20250523.html) (15 UKl 2/25, 23 May 2025) rejected a consumer association’s application to stop the training. On a summary examination it could not find that
legitimate interest under Art. 6(1)(f) fails to justify the processing; users had to expect the use only for data posted from 26 June 2024. For third parties’ special-category data it assumes, subject to a reference to the CJEU, that the prohibition of Art. 9
first has to be activated by a request of the person concerned. The [Higher Regional Court of Schleswig-Holstein](https://www.gesetze-rechtsprechung.sh.juris.de/perma?d=NJRE001616802) (6 UKl 3/25, 12 August 2025) rejected a similar application for lack of urgency
and left the merits open, but says that processing such data is in principle prohibited and cannot be the subject of a balancing. Our reading for an audit: the Cologne judgment is an argument for legitimate interest, not a clearance.
The page also adds the CJEU’s judgment in [C-492/23 *Russmedia*](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62023CJ0492) of 2 December 2025, which is not about AI: the operator of an online marketplace that publishes its users’ advertisements
for its own commercial purposes can be a controller of the personal data in them and, where it has to expect special-category data, must identify such advertisements before publication. How far that carries over to training data is not decided.

**GDPR — smart glasses with AI features.** The [EDPB’s Statement 01/2026](https://www.edpb.europa.eu/system/files/2026-11/20261013_edpb_012026_statement_smart-glasses_en.pdf) of 13 October 2026 — preliminary reflections, not guidelines — says that the fair balance
required for legitimate interest would be particularly difficult to demonstrate for AI training, which bystanders would not expect. Two interim judgments of the District Court of Amsterdam of 24 December 2026
([12601](https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBAMS:2026:12601), [12602](https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBAMS:2026:12602)) prohibit Meta Ireland from processing recordings of people living in the Netherlands made with its glasses,
AI training included, for as long as it has no valid legal basis: Meta had not explained its purposes and legal basis in the proceedings.

**GDPR — review reports and cross-border procedure.** The page now covers [Art. 97](reference_gdpr.md#audit-relevant-anchors): the Commission’s evaluation reports of 24 June 2020 ([COM(2020) 264](https://publications.europa.eu/resource/cellar/ccb3dc23-b6d5-11ea-bb7a-01aa75ed71a1.0001.03/DOC_1))
and 25 July 2024 ([COM(2024) 357](https://publications.europa.eu/resource/cellar/91844ce9-4a5f-11ef-acbc-01aa75ed71a1.0020.03/DOC_1)), what they say on AI, anonymisation, legitimate interest and Art. 22, and the next report, which the second one places in 2028.
A new anchor sets out [Regulation (EU) 2025/2518](https://publications.europa.eu/resource/cellar/96d99c7a-d704-11f0-8da2-01aa75ed71a1.0006.03/DOC_1), which lays down additional procedural rules for enforcing the GDPR in cross-border cases, applies from 2 April 2027 and does not amend the GDPR:
what makes a complaint admissible, early resolution, the time limits for the lead supervisory authority (a draft decision within 15 months, extendable once by no longer than 12 months on an exceptional basis), the preliminary findings and the three to six weeks to answer them,
access to the file and confidentiality claims. The scope note of the page names these procedural rules, and one checklist item was added.

**GDPR — supervisory practice.** An enforcement example on Art. 22: a fine of EUR 492,000 that the EDPB Annual Report 2025 lists for the Hamburg supervisory authority, for automated rejections of credit card applications that the company did not adequately explain. According to the authority’s
[news item of 30 September 2025](https://datenschutz-hamburg.de/news/zwischenbilanz-2025-hmbbfdi-verhaengt-bussgelder-von-insgesamt-775000-euro) and its
[activity report for 2025](https://datenschutz-hamburg.de/fileadmin/user_upload/HmbBfDI/Datenschutz/Taetigkeitsberichte_Datenschutz/Taetigkeitsberichte_PDF/34._Taetigkeitsbericht-Datenschutz_2025.pdf), the company had not sufficiently fulfilled the information and access
obligations for automated decisions in several cases; its cooperation was taken into account as considerably mitigating. From the same report, a new entry under *Germany* gives the authority’s own account of AI in its supervisory practice — among other things its audit of an LLM system
used in the city’s administration, its reservations about consent for LLM-based meeting minutes among employees, and its expectation of a DPIA in most cases before AI is used in education and as a general rule before AI telephone assistants are used in medical practices —
and its fine statistics for 2025 (19 fines, EUR 776,571 in total). It is one authority’s account, not guidance.

**EU AI Act — Art. 77.** The page now covers the authorities protecting fundamental rights that each Member State had to list by 2 November 2024, the Commission’s
[consolidated list](https://digital-strategy.ec.europa.eu/en/policies/fundamental-rights-protection-authorities-ai-act) — entries for all 27 Member States when read on 27 December 2026 — and their powers as amended by the Digital Omnibus (Reg. (EU) 2026/1744):
requests for information and documentation go to the market surveillance authority, which shall grant access subject to the conditions of that article. One checklist item was added.

**EU AI Act — dated mandates and their outcomes.** The General-Purpose AI Code of Practice of 10 July 2025 (Art. 56(9)); the Commission’s
[draft guidance and reporting template on serious incidents](https://digital-strategy.ec.europa.eu/en/consultations/ai-act-commission-issues-draft-guidance-and-reporting-template-serious-ai-incidents-and-seeks) of 26 September 2025 (Art. 73(7)) — a draft, with no final guidance found in the places named on the page; the Commission’s
[list of single points of contact](https://digital-strategy.ec.europa.eu/en/policies/market-surveillance-authorities-under-ai-act) for market surveillance (Art. 70(2)), which on 27 December 2026 named one for 24 Member States and none for Austria, Belgium and Croatia;
the classification guidelines of Art. 6(5), still a draft; and the post-market monitoring plan, for which Art. 72(3) since the Digital Omnibus requires guidance with a template by 2 September 2027 (before: an implementing act by 2 February 2026). The dates still to come under Arts. 2(13), 96(1)(g) and 112
and the recurring reporting duties of Arts. 5, 57, 74 and 99 are listed with them. No annual report of the Commission on real-time remote biometric identification (Art. 5(7)) was found in the places named on the page, and no annual report of an AI regulatory sandbox (Art. 57(16)) on the sites of the
national authorities it names; the authorities of the other Member States were not checked. Of the sandboxes found running, the Danish one (established in the autumn of 2023, according to the foreword of one of its exit reports) and Luxembourg’s Sandkëscht (launched on 21 May 2024) have existed for more than a year;
both were set up before 2 August 2026. Spain’s pilot under Royal Decree 817/2023 has ended and left a results report (September 2026); the Bundesnetzagentur’s page speaks of the planned establishment of the German sandbox in spring 2027.

**EU AI Act — prohibited practices (Art. 5).** The Commission’s [guidelines on prohibited AI practices](https://ec.europa.eu/newsroom/dae/redirection/document/112367) (C(2025) 5052 final) are now read in full; their [entry](reference_eu_ai_act.md#guidance-codes-of-practice-soft-law) says which of their dates the Digital Omnibus has overtaken.
Also read in full are three [expert studies on Art. 5](https://digital-strategy.ec.europa.eu/en/library/three-studies-various-aspects-article-5-ai-act) that external authors wrote for the Commission (library, 8 May 2026); they are neither guidance nor a Commission position, and two of them show that they are older than their publication.
A new entry names five points on which guidelines and studies do not say the same, among them emotion inference from text, the terrorist-threat exception and the fundamental rights impact assessment.

**CRA.** The [timeline](reference_eu_cra.md#application-timeline-as-it-stands) gained two dates from the Regulation: 11 June 2028, until which EU type-examination certificates and approval decisions on cybersecurity requirements issued under other Union harmonisation legislation remain valid (Art. 69(1)),
and 11 December 2030, the date by which the Commission shall submit its first report on the evaluation and review of the Regulation (Art. 70(1)). For Art. 35(2) — Member States shall strive to ensure a sufficient number of notified bodies by 11 December 2026 — the page gives the state of the Commission’s
[NANDO database](https://webgate.ec.europa.eu/single-market-compliance-space/notified-bodies/notified-body-list?filter=legislationId:167953,notificationStatusId:1) on 27 December 2026: no notified body with an active notification under the Regulation. The recurring duties of Arts. 9(2) and 52(13) are listed.
The CRA and EU AI Act pages also name three relative deadlines as our reckoning: the Commission’s reports on the delegation of power (AI Act Art. 97(2), CRA Art. 61(2)) and ENISA’s first technical report (CRA Art. 17(3)).

**United Kingdom.** The [UK page](reference_uk_ai_white_paper.md#recent-changes-rolling-last-5) records the CMA’s interim measures directions of 14 December 2026 against Meta: rival AI assistants and agents must be allowed to deliver messages on WhatsApp to UK users on terms no less favourable than those of 8 December 2026.
The Cyber Security and Resilience (NIS) Bill awaits Royal Assent; Lords amendment 107B requires a statement to Parliament on essential activities within 12 months of the Act being passed, in place of a wider review that named frontier AI. Both compliance dates of the CMA’s conduct requirements on Google’s
general search have passed, while the CMA’s pages showed no entry after 4 August 2026 on 27 December 2026; Google’s first compliance reports are due on 3 January 2027 (publisher requirement) and 17 January 2027 (fair ranking requirement).

**Council of Europe.** The [treaty chart](reference_coe_ai_convention.md#recent-changes-rolling-last-5), read with status as of 28 December 2026, shows three ratifications of CETS 225 and no entry-into-force date.

**Watched sources.** New for DORA: the EBA pages on the Guidelines, on the reporting of the registers and on the reporting frameworks, the EUR-Lex view of the NIS 2 Directive and the European Commission’s page on cyber resilience in finance.
New for the EU AI Act: the Commission’s pages on the authorities protecting fundamental rights, on market surveillance authorities and on its AI Act guidelines, and the sandbox entries on the [AI Act Single Information Platform](https://ai-act-service-desk.ec.europa.eu/en/national-resources?sip_local_contact_category_target_id=59).
New for the GDPR: the text of Regulation (EU) 2025/2518.

---

## 2026-12-25 — NIST Privacy Framework 1.1: what changed in the Core since 1.0

**`substantive`** for the NIST ITL page, as an addition without re-observation; no other page was touched

- **[NIST ITL landscape](reference_nist_itl_landscape.md)** — [Privacy Framework 1.1](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.40.pdf)
  (CSWP 40, final, 2026-12-08; on the page since 11 December) is now read in full, with its web appendices,
  use guide and roadmap, and its Core is compared with version 1.0. The 1.0 subcategory on evaluating data
  analytic inputs and outputs for bias (ID.RA-P2) is withdrawn to keep the Core technology-neutral. Some
  identifiers carry a different outcome than in 1.0, so a mapping cannot be carried over by identifier alone.
  On 25 December 2026 the GDPR and ISO/IEC 27701 crosswalks, contributed by third parties, were listed on
  NIST’s page for version 1.0; the crosswalk of 1.1 to CSF 2.0 is announced for early 2027. New checklist item.

---

## 2026-12-23 — DORA: Board of Appeal confirms that integrated data-centre and colocation services are ICT services

**`substantive`** for the DORA page, as an addition without re-observation; no other page was touched

- **[DORA](reference_dora.md)** — the Joint Board of Appeal of EBA, EIOPA and ESMA dismissed the appeal of InterXion HeadQuarters B.V.
  against its designation of 11 November 2025 as a critical ICT third-party service provider
  ([decision BoA-D-2026-3](https://www.esma.europa.eu/sites/default/files/2026-12/BoA-D-2026-3_Decision_InterXion_HeadQuarters_appeal_DORA.pdf),
  dated 30 November 2026, published 22 December 2026; 142 pages, read in full). The Board holds that the company’s integrated
  data-centre and colocation services are ICT services within Art. 3(21) DORA — the service is assessed as a whole, not element by
  element — while a physical service that is important to an ICT system is not, without more, an ICT service. The registers of
  information are the primary and mandatory source for the criticality assessment, without being legally conclusive. Which
  denominator the quantitative sub-criteria require is left unresolved. A decision in one case, without prejudice to the EU Courts;
  it changes neither the Regulation nor the list of designated providers. New on the page: an anchor for the decision and an
  extended checklist item on the register of information. Watched source list: the
  [Board of Appeal’s page](https://www.esma.europa.eu/about-esma/governance-structure/board-appeal) is a new watch target for DORA.

---

## 2026-12-21 — Post-quantum: ANSSI recommends larger classical keys as a transitional precaution; CSA: shared responsibility model and reference architecture for AI agents

**`substantive`** for the NIST ITL page, **`editorial`** for the CSA and DORA pages — all three as additions without
re-observation; no other page was touched

- **[NIST ITL landscape](reference_nist_itl_landscape.md)** — on 18 December 2026 the French agency ANSSI published an
  [opinion on elliptic curves and the post-quantum transition](https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/):
  as a precaution it recommends parameter sizes of at least 384 bits for elliptic curves and at least 3072 bits for RSA, to be
  applied transitionally where that can be done faster than the post-quantum transition, and hybrid post-quantum key exchange
  as soon as possible. A recommendation, not law, and the opinion sets no date for it; it speaks of uncertainties about the
  security levels of traditional asymmetric problems and does not say that a key size has been broken. From its reference
  list: the Chrome Security Team’s [post of 3 December 2026](https://blog.google/security/keeping-https-connections-safe-in-chrome/) —
  as of 15 March 2027 Chrome intends to stop trusting CA keys using ECDSA P-256 in certificate chains that lead to a root in
  the Chrome Root Store; per the [Chrome Root Program’s announcement](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o)
  this is expected in Chrome 164 and higher and at this time concerns CA certificates only. Three further root programmes have published dates of their own: Microsoft’s planned timeline for removing trust in ECDSA P-256 root certificates is 23 February 2027 for Windows and 15 March 2027 for Edge ([announcement](https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md#december-4-2026)); Apple will block P-256 CA certificates in its root programme on 15 March 2027, for every Trust Purpose ([Root Program Policy 2.1](https://github.com/apple/apple-root-program/blob/main/policy.md#171-ecdsa-p-256-keys-in-ca-certificates), Section 1.7.1); and from that day Firefox will no longer trust P-256 root and intermediate certificates ([Mozilla’s message](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c)). ANSSI’s [guide on cryptographic mechanisms](https://messervices.cyber.gouv.fr/guides/mecanismes-cryptographiques) (version 3.00, March 2026), read beside the opinion, asks in its rule for elliptic curves for a subgroup order that is a multiple of a prime of at least 250 bits and names P-256 as conforming; the opinion says ANSSI will update its main guides. New on the page: the opinion with its annex on TLS, OpenSSH, IPsec and WireGuard; one checklist item
  extended, one added.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** — CSA released two further papers of its AI agent series on
  14 December 2026, both read in full: the [Agent Shared Security and Safety Responsibility Model (Agent 3SRM)](https://cloudsecurityalliance.org/artifacts/agent-shared-security-and-safety-responsibility-model-agent-3srm)
  — a Tool Provider designation beside the five AICM supply-chain roles, non-delegable accountability of the Agent Owner for
  authorizing, scoping and overseeing the deployment, and five questions per control: who sets the requirement, who implements
  or operates the control, who supplies the evidence, who accepts the result and who remedies a failure — and
  [AI Agents: Architecture and Control Plane](https://cloudsecurityalliance.org/artifacts/ai-agents-architecture-and-control-plane), the ten-layer
  reference architecture by which Part 3 allocates responsibility and in which Part 2 places the control plane that Part 7
  defines. By their own statement Part 3’s allocation and Part 2’s architecture are proposals. One checklist item added.
- **[DORA](reference_dora.md)** — a cross-reference at Art. 6(4) of the RTS on ICT risk management (Delegated Regulation (EU)
  2024/1774) to the ANSSI opinion and the Chrome date. Neither text mentions DORA; reading them with Art. 6(4) is our reading.
  No change to the Regulation or to an ESA text.

---

## 2026-12-17 — DORA: second annual designation of critical ICT third-party providers

**`substantive`** for the DORA page, as an addition without re-observation; no other page was touched

- **[DORA](reference_dora.md)** — on 16 December 2026 EBA, EIOPA and ESMA published their annual list of critical ICT
  third-party providers ([press release](https://www.eba.europa.eu/publications-and-media/press-releases/eba-eiopa-and-esma-designate-19-ict-third-party-providers-critical-based-their-2026-dora-designation)),
  the second annual designation: 19 providers, with the EBA named as Lead Overseer. According to the press release,
  Oracle EMEA Holdings Limited and Digital Realty Trust are designated from 2027 in place of Oracle Nederland BV and
  InterXion HeadQuarters B.V., each a company of the same group; the other 17 names are those of the 2025 list apart
  from spelling. A designation, not a change to the Regulation — neither the press release nor the list sets a date or an
  obligation for financial entities. New on the page: Art. 31(3), (5) and (12) — the group view, the provider's duty to
  notify the financial entities it serves, and the condition for using a designated provider established in a third
  country.

---

## 2026-12-14 — CETS 225: third ratification (Albania); CRA: FAQ on conformity assessment; DORA: BaFin dates for the post-quantum transition; EU AI Act: German implementing act; GDPR: General Court in T-8/24 and the PANAME privacy-audit tool; Switzerland: consultation on DSG remedies

**`substantive`** for the CETS 225, CRA, DORA, EU AI Act, GDPR, UK and Switzerland pages, **`editorial`** for the CSA,
NIST ITL, NIST AI RMF and Berkeley CLTC pages — first as additions without re-observation, then, later the same day, with a
re-observation of all watched sources (last item below); the ISO/IEC 42001 and ISO/IEC 23894 pages were not touched

- **[Council of Europe AI Convention (CETS 225)](reference_coe_ai_convention.md)** — the Treaty Office's
  [monthly overview](https://www.coe.int/en/web/conventions/recent-changes-for-treaties-monthly-summary) lists Albania's ratification under 11 December 2026: the third ratification and the
  second by a Council of Europe member state. Still not in force — Art. 30(3) needs five, including three member
  states. The treaty chart was not read; its "status as of" date and any declaration by Albania are open. The
  [Switzerland page](reference_ch_ai_data_protection.md) follows the new count.
- **[EU Cyber Resilience Act](reference_eu_cra.md)** — the Commission services published an
  [FAQ on the conformity assessment regime](https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act) on 11 December 2026: guidance, no new date and no new
  obligation. Where third-party assessment is mandatory, a missing notified body creates no exemption and, by itself, no
  fallback to internal control. New on the page: the modules of Annex VIII, the open-source derogation
  (Art. 32(5)), Art. 35(2) and two checklist items. **Corrected:** the Class I condition also counts common
  specifications and requires certification schemes at assurance level at least 'substantial' (Art. 32(2)); for
  critical products the provision is Art. 32(4).
- **[Glossary](glossary.md)** — **corrected:** the hover definitions of "Annex III" and "Conformity
  assessment" described the EU AI Act only, also on the CRA page; they now name both acts.
- **[DORA](reference_dora.md)** — BaFin's [supervisory communication 11/2026 (BA)](https://www.bafin.de/SharedDocs/Veroeffentlichungen/DE/Aufsichtsmitteilung/2026/aufsichtsmitteilung_11_2026_ikt-risiken_aus_quantencomputing_in_finanzunternehmen_ba.html)
  of 7 December 2026 sets out what it expects of the entities it supervises in the move to post-quantum cryptography: a
  management-approved roadmap by 30 June 2027, a complete cryptographic inventory and contractually secured plans of critical ICT
  providers by the end of 2028, a risk assessment and migration plan by the end of 2029, priority migration by the end of 2030 and
  the rest by the end of 2035 at the latest — expectations of one national supervisor, not DORA requirements. Also added:
  Europol's report on prioritising post-quantum migration in financial services (21 January 2026).
- **[GDPR](reference_gdpr.md)** — the General Court [dismissed Meta's action in T-8/24](https://infocuria.curia.europa.eu/tabs/redirect/juris/liste.jsf?num=T-8/24)
  (9 December 2026) against the EDPB's urgent binding decision under Art. 66(2): Meta could not rely on Art. 6(1)(b) or (f)
  for behavioural advertising, and the controller bears the burden of proving necessity. No appeal was listed on 14 December 2026;
  the time limit is two months and ten days from notification.
- **[Switzerland](reference_ch_ai_data_protection.md)** — the Federal Council opened consultation 2026/61 on 11 December 2026
  (deadline 2 April 2027): a person who filed a complaint could request an appealable ruling from the EDÖB (draft DSG
  Arts. 49(4) and 52(2bis)). A draft, not law.
- **[UK](reference_uk_ai_white_paper.md)** — the CMA opened a Competition Act investigation (9 December 2026) into whether Meta
  keeps rival AI agents off WhatsApp and is minded to impose interim measures; no finding of infringement. The Cyber Security
  and Resilience (NIS) Bill is at Commons consideration of the Lords message (listed 14 December 2026), not yet an Act. NCSC blog
  of 1 December 2026 on AI's offensive cyber capability added.
- **[EU AI Act](reference_eu_ai_act.md)** — the AI Office's procured study *Evaluating AI Models for Harmful Manipulation*
  (9 December 2026) added under soft law, labelled as a study, not guidance.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** — CSA's papers on the agentic control plane and on defining AI
  agents (7 December 2026; read in full: the control plane's normative definition, the minimum evidence an Owner needs from a
  provider of an agent consumed as a service, and a membership rule for what counts as an agent), AICM v1.1 (22 June 2026, 247 control objectives) and OWASP's GenAI Data Security
  Best Practices v2.0 Part 4 on agentic and tool/MCP data security (11 December 2026).
- **First read of the new watch targets** (BaFin, Europol, ANSSI, BSI; each read back to 16 June 2026): on the
  [GDPR page](reference_gdpr.md), [PANAME](https://cyber.gouv.fr/actualites/la-cnil-inria-le-peren-et-lanssi-publient-paname/), an open-source
  library of CNIL, Inria, PEReN and ANSSI for testing whether an AI model memorises personal data, linked to the extraction tests
  EDPB Opinion 28/2024 expects, and Europol's report *Harvest now, decrypt later* (7 October 2026); on the [DORA page](reference_dora.md),
  BaFin's non-binding DORA implementation notes (2024, amended 2025; the BAIT are repealed in full at the end of 2026) and Europol's
  report on quantum computing and cryptocurrencies;
  on the [NIST ITL page](reference_nist_itl_landscape.md), Germany's national post-quantum guideline (high-risk use cases by the end
  of 2030), the BSI's AI audit catalogue A5 (community draft v0.9) and the G7 Cybersecurity Working Group's call to action on
  post-quantum cryptography; on the [CRA page](reference_eu_cra.md), the national CRA authorities in Germany and France; on the
  [CSA page](reference_csa_agentic_profile.md), the BSI's paper on agentic offensive frameworks. Followed up the same day: the German
  CRA implementing act was promulgated on 25 November 2026 (BGBl. 2026 I Nr. 355; most of it applies from 11 December 2027); on the
  CSA page, ANSSI's *Securing an agentic AI system* (30 October 2026) and the INESIA report *Evaluating AI in cybersecurity*
  (7 December 2026); on the CRA, CSA and NIST ITL pages, the BSI's situation report 2026 (read in full). From the first read
  of ANSSI's guide catalogue: ANSSI's security recommendations for RAG systems on the CSA page and its post-quantum IPsec guide
  (hybrid key exchange with ML-KEM mandatory) on the NIST ITL page. Also on the NIST ITL page: AISI Deutschland, Germany's AI Safety
  and Security Institute (working since 31 August 2026; no regulatory role), the G7 cyber agencies' minimum elements for an AI bill
  of materials (12 May 2026, guidance) and the BSI's 2030 date for quantum-safe VS-NfD products.
- **Post-quantum cryptography** — on the [CRA page](reference_eu_cra.md), ENISA's news item of 7 December 2026 (crypto agility,
  hybridisation, cryptographic bills of materials); on the [NIST ITL page](reference_nist_itl_landscape.md), the ANSSI opinion
  (4 December 2026: sensitive systems migrated by the end of 2030; quantum threat in qualification requirements from 2027 and
  2028), the BSI press release (3 December 2026) and the G7 Cybersecurity Working Group chair statement (3 December 2026).
- **Documents earlier read only in part, now read in full** — on the [NIST AI RMF page](reference_nist_ai_rmf.md), the drafts
  SP 2400-102e2026 (agentic attack identifiers; "assume a breach") and SP 2400-801 and the workshop report IR 8621 (a possible split of
  SP 800-61 into a cybersecurity part and a misuse-and-malfunction part); on the [DORA page](reference_dora.md), BaFin's implementation
  notes on Art. 16 DORA (21 August 2025: further German institutions apply DORA from 1 January 2027) and the EU post-quantum roadmap;
  on the [CRA page](reference_eu_cra.md), the roadmap (software updates as a high-risk example; cryptographic bills of materials) and the
  ECCG Agreed Cryptographic Mechanisms 3.0; on the [EU AI Act page](reference_eu_ai_act.md), the draft guidelines on the new prohibitions
  (foreseeability, red-teaming, the interplay with the DSA); on the [Switzerland page](reference_ch_ai_data_protection.md), BAKOM's report on
  sectoral measures and its guide for an AI code; on the [UK page](reference_uk_ai_white_paper.md), the ICO guidance chapters on lawfulness
  and safeguards, the AI Champions' summaries, the ICO report on foundation model developers and Ofcom's discussion paper on AI in
  telecoms; on the [GDPR page](reference_gdpr.md), the DSK orientation aid on hospital information systems, the EDPB letter of
  12 November 2026, Guidelines 04/2026 and the judgment in T-8/24 (Art. 66(2): an urgent binding decision is binding on all supervisory
  authorities concerned, and its territorial scope is not limited to the requesting authority's territory); on the [CSA page](reference_csa_agentic_profile.md), the AI maturity paper and
  the ARTEX paper; on the NIST AI RMF page also the draft SP 800-239; on the DORA page also the EBA Risk Assessment Report of
  November 2026 (post-quantum migration plans of banks).
- **Germany implements the AI Act** — on the [EU AI Act page](reference_eu_ai_act.md), the German implementing act (KI-MIG,
  in force 29 July 2026): the Federal Network Agency as default market surveillance authority, BaFin for AI systems in regulated
  financial activities, national fines of up to EUR 50,000 for certain breaches; a check of the Federal Law Gazette on
  14 December 2026 found no amendment of the KI-MIG and no ordinance on AI regulatory sandboxes under its section 13(4); on the [DORA page](reference_dora.md), the duty under section 10(2) KI-MIG for BaFin to draw
  up its own specifications, in agreement with the Federal Network Agency and the CRA market surveillance authority, for testing
  the cybersecurity of high-risk AI systems and the G7 Cyber Expert Group's exercise of May 2026.
- **Watched sources** — the Treaty Office's monthly overview is now a watch target for CETS 225. New watch targets:
  BaFin's list of supervisory communications and Europol's newsroom for DORA, ANSSI's news list and
  BSI's press feed for the NIST ITL page, ANSSI's guide catalogue on MesServicesCyber for the CSA page, BaFin's news items for DORA,
  BaFin's page on AI market surveillance for the EU AI Act page and the AISI Deutschland page for the NIST ITL page; bafin.de,
  cyber.gouv.fr, messervices.cyber.gouv.fr, europol.europa.eu and bsi.bund.de added to the source-domain allowlist.
- **Re-observation of all watched sources (later the same day)** — no new act, standard or guidance since the last pass on any
  page. In the registers: a [corrigendum of 26 November 2026](https://data.europa.eu/eli/reg_del/2025/1190/corrigendum/2026-11-26/oj) to the DORA regulatory
  technical standards on threat-led penetration testing, [Commission Delegated Regulation (EU) 2025/1190](https://data.europa.eu/eli/reg_del/2025/1190/oj); it
  changes, among other things, Art. 7(1)(f)(iv) — external testers may not be employed by, or provide services to, *a provider*
  that simultaneously performs blue team tasks for an entity involved in the test (the published text said *a threat intelligence
  provider*). **Gap closed:** these standards had not been on the [DORA page](reference_dora.md); they are now an anchor — who has
  to test, who may test and the documents each phase produces. **Added, though older than the last pass:** the Commission's
  [Action Plan on Cybersecurity and Artificial Intelligence](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026DC0577) (COM(2026) 577, 7 July 2026) on the
  [EU AI Act](reference_eu_ai_act.md), DORA and [CRA](reference_eu_cra.md) pages — a policy document, not law: an EU evaluation
  capacity for AI models (2027), a blueprint for structured access to advanced AI capabilities and a testing platform (both dated
  Q4 2026), and the EU Grand Challenge on AI-assisted vulnerability remediation, [launched on 11 December 2026](https://digital-strategy.ec.europa.eu/en/news/commission-launches-challenge-ai-powered-cybersecurity);
  ENISA's [Technical Competence Requirements for CRA Notified Bodies](https://www.enisa.europa.eu/publications/technical-competence-requirements-for-cra-notified-bodies) (June 2026) on the CRA page; and the Cloud
  Security Alliance's paper on post-quantum key management and three ANSSI technical sheets of 2 February 2026 on the post-quantum
  transition of TLS 1.3, SSHv2 and IPsec on the [NIST ITL page](reference_nist_itl_landscape.md). Not read: the
  ISO catalogue pages for ISO/IEC 42001 and ISO/IEC 23894 (bot challenge) and the CETS 225 treaty chart (its data did not load);
  those three pages keep their observation date of 4 December 2026.

---

## 2026-12-11 — NIST: draft SI RMF 2.0, the successor to AI RMF 1.0; COSIS control overlays in draft; Privacy Framework 1.1; tighter post-quantum timeline announced

**`substantive`** for the NIST AI RMF and NIST ITL pages (both re-observed 2026-12-11) and, as additions
without re-observation, for the UK and EU AI Act pages; the other nine pages were not re-observed

- **[NIST AI RMF](reference_nist_ai_rmf.md)** — re-observed. NIST released the **initial public draft of the
  SI RMF 2.0** (NIST SP 2400-101 ipd, 2026-12-09), the successor to AI RMF 1.0; comments until 8 February 2027,
  webinar on 15 December 2026. It keeps the four functions and the 72 subcategory numbers of 1.0; NIST's news
  release calls it backward-compatible, the draft says the changes are intended to be. MAP 4.2 now asks for a
  registry of internal risk controls for proprietary and third-party components; MEASURE 3.3 adds that
  overrides of system outputs are tracked and measured. The draft rewords the subcategories throughout and lists
  eight trustworthiness characteristics: "fair" is redefined, and "accurate, with systematic error managed" is
  new. RMF 1.0 remains the published final
  version until 2.0 is final.
- **[NIST ITL landscape](reference_nist_itl_landscape.md)** — re-observed. **NIST IR 8605 and 8605A** (initial
  public drafts, 2026-12-11): the COSIS control overlays for SI systems on the SP 800-53 baseline — the
  methodology and an overlay for predictive systems; comments until 12 February 2027. **NIST Privacy Framework
  1.1** (CSWP 40, final, 2026-12-08), with a section on privacy risks in machine-learning systems.
  **Post-quantum:** NIST's statement of 3 December 2026 announces a revised and more aggressive deprecation
  timeline for quantum-vulnerable algorithms. NIST's programme and standards pages were updated on
  9 December 2026.
- **[UK](reference_uk_ai_white_paper.md)** — addition (page not re-observed): the ICO's guidance on automated
  decision-making is **final** since 9 December 2026. The UK GDPR anchor and the checklist now keep apart the
  two questions the guidance keeps apart: meaningful human involvement before a decision is applied, and human
  intervention that can change a solely automated decision the person challenges.
- **[EU AI Act](reference_eu_ai_act.md)** — additions (page not re-observed): the Commission's proposal for a
  European Product Act, COM(2026) 1184 of 10 December 2026, would amend the AI Act — Art. 47 (EU declaration of
  conformity) deleted, a new Art. 47a would put the declaration into a digital product passport. A proposal,
  not law. The [application timeline](reference_eu_ai_act.md#application-timeline-as-amended-by-the-omnibus)
  now also says when the high-risk regime reaches systems already on the market (read 2026-12-12): Art. 111(2),
  as replaced by the Digital Omnibus, applies the Act to high-risk systems placed on the market or put into
  service before the date of application of Chapter III only if, as from that date, their designs change
  significantly; the text as published in 2024 named 2 August 2026. Art. 113 now sets Chapter III, Sections 1
  to 3, to apply from 2 December 2027 (Annex III) and 2 August 2028 (Annex I) — in our reading the cut-offs.
  Recital 39 of the Omnibus reads the cut-off per type and model. Also new: the Art. 2(2) limit for products
  under Annex I Section B, which since the Omnibus includes the Machinery Regulation (EU) 2023/1230; Art. 113,
  third paragraph, point (d) (Arts. 102 to 110 from 27 July 2026); and a checklist item for systems already on
  the market.
- **Watched sources** — the NIST AI RMF entry now watches the SI RMF landing page; the NIST ITL entry adds
  NIST's post-quantum page.

## 2026-12-04 — EU AI Act: two new prohibitions apply; post-quantum cryptography on the DORA, NIST, CRA and GDPR pages; CRA guidance in the Official Journal and first CRA standards; Switzerland: consultation planned for spring 2027; UK regulators on consumer AI agents

**`substantive`** for the EU AI Act, CRA, DORA, NIST AI RMF, UK, Switzerland and GDPR pages ·
**`editorial`** for the other six (all thirteen re-observed 2026-12-04; documents read later are
dated on the pages)

- **[EU AI Act](reference_eu_ai_act.md)** — re-observed. **Two prohibitions are in application
  since 2 December 2026:** Art. 5(1)(ba) and (bb), added by the Digital Omnibus — AI systems
  that generate or manipulate non-consensual intimate or sexually explicit material of
  identifiable persons, and AI systems that generate or manipulate child sexual abuse material
  (Art. 113, third paragraph, point (a)); a draft addendum to the Commission's guidelines on
  prohibited practices is in consultation until 8 January 2027. The date by which generative
  systems already on the market before 2 August 2026 had to meet the marking duty of Art. 50(2)
  — 2 December 2026, Art. 111(4) — has passed. New in draft: the AI Office's template for the
  fundamental rights impact assessment under Art. 27(5), feedback until 15 January 2027. Both
  drafts were read; the page states the extent and what they say. Governance: AI Board tenth
  meeting (new Rules of Procedure), Advisory Forum second meeting, Scientific Panel second
  regular meeting — the panel contributed questions to the AI Office's requests for information
  to OpenAI and Anthropic on loss-of-control incidents; no result published. Register pass:
  nothing newer than Implementing Regulation (EU) 2026/2487 and Communication C/2026/6005; no
  harmonised-standard decision for the Act after (EU) 2026/2274 in the register; high-risk
  guidelines still a draft.
- **[EU Cyber Resilience Act](reference_eu_cra.md)** — re-observed. The Commission's guidance is
  now in the Official Journal as **Communication C/2026/6013** (17 November 2026). The text
  released on 27 July 2026 was a draft whose content the Commission had approved (C(2026) 5252
  final); under that communication the guidance applies only from its formal adoption. The July
  text could not be obtained, so the two texts were not compared. CEN and CENELEC have published
  **EN 40000-1-1** (vocabulary) and **EN 40000-1-2** (principles, product risk management,
  lifecycle), among the first standards under the CRA standardisation request — no citation of
  their references in the Official Journal was found, so the page states no presumption of
  conformity. ENISA became a Top-Level Root in the CVE Program (3 December 2026). Register pass:
  no other new entry. New anchor on cryptography: Annex I requires encryption by state of the
  art mechanisms, and Example 48 of the guidance says that a change of algorithm foreseen in the
  risk assessment should not be considered a substantial modification; neither text names
  post-quantum cryptography. The EU roadmap of June 2025 says cryptographic agility would need
  to be implemented according to the CRA from December 2027. Also on the page: the ECCG's
  **Agreed Cryptographic Mechanisms, version 3.0** (December 2026), the EU certification list —
  ML-KEM, ML-DSA and hash-based signatures are recommended, the lattice-based ones in hybrid
  form; a certification document, not a CRA requirement.
- **[DORA](reference_dora.md)** — added: **Delegated Regulation (EU) 2024/1774, Art. 6(4)** —
  the policy on encryption and cryptographic controls must provide for updating or changing
  cryptographic technology, where necessary, on the basis of developments in cryptanalysis; Art.
  7(4) requires a register of certificates. Set beside it: the joint statement of ONCD, NSA and
  CISA of 2 December 2026 on discoveries by AI companies that affect some cryptography in use,
  the UK NCSC statements of 1 and 2 December, and the EBA's Innovation Trends Factsheet 2026 (3
  December: banks need to start preparing now for post-quantum cryptography; the factsheet names
  the end of 2030 for high-risk and the end of 2035 for medium-risk use cases); reading them
  onto Art. 6(4) is the page's own mapping. The page also carries the EU Coordinated
  Implementation Roadmap for the transition to post-quantum cryptography (11 June 2025), which
  names DORA and recommends initial national roadmaps by the end of 2026 and the transition of
  high-risk use cases by the end of 2030, with its FAQ of 15 April 2026 (the deadlines apply to
  deployment; the work stream will not publish sector-specific guidance); the G7 Cyber Expert
  Group's roadmap statement for the financial sector (January 2026; not prescriptive; the most
  critical systems for example in 2030–32); and the UK NCSC's migration timelines (2028, 2031,
  2035) with its blog on cryptographic agility of 3 December 2026. Pending: the Quantum Act
  proposal COM(2026) 965 (25 November 2026), Arts. 24–26 on the post-quantum transition, and the
  proposal to amend the NIS 2 Directive, COM(2026) 13 (20 January 2026), under which national
  cybersecurity strategies would have to include policies for the transition to post-quantum
  cryptography — proposals that do not amend DORA. Register pass: no new entry; ESMA announced a
  common supervisory action on AI in investment services (MiFID II).
- **[NIST AI RMF](reference_nist_ai_rmf.md)** — re-observed. Two initial public drafts in the SP
  2400 series: **SP 2400-102e2026**, the adversarial machine learning taxonomy, now with a
  taxonomy for agentic systems (9 November 2026, comments until 18 December) — the page of NIST
  AI 100-2e2025 is unchanged; in our reading it remains the edition to cite — and **SP
  2400-801**, practices for evaluating uplift (24 November 2026, comments until 22 February
  2027); also **IR 8621**, the report on the incident-management workshop. The AI RMF 1.0 is
  still being revised; no agentic profile.
- **[NIST ITL Standards Landscape](reference_nist_itl_landscape.md)** — added the post-quantum
  strand: **NIST IR 8547**, Transition to Post-Quantum Cryptography Standards, final since 27
  October 2026, with FIPS 203, 204 and 205 (unchanged since August 2024), and the US texts
  around it: the joint statement of 2 December 2026, the NSA advisory of December 2026 with six
  immediate actions, Executive Order 14412 and OMB Memorandum M-26-15 (for the prioritised
  federal systems, key establishment by the end of 2030 and digital signatures by the end of
  2031). Also on the page: NIST CSWP 39 on crypto agility (final, 19 December 2025) and NIST's
  notices that it will revise its TLS guidelines SP 800-52 Rev. 2 (19 November 2026; the
  revision is expected to add support for post-quantum algorithms) and SP 800-56C Rev. 2 on key
  derivation in key establishment (6 January 2026). Also the joint statement of Anthropic and
  OpenAI of 5 December 2026: the weaknesses their researchers found do not affect NIST's
  post-quantum standards, and both companies bring the migration of their own systems forward to
  the first half of 2027. Programme and standards pages unchanged.
- **[UK](reference_uk_ai_white_paper.md)** — re-observed. The Cyber Security and Resilience Bill
  is with the Lords for consideration of Commons amendments (sitting listed for 7 December
  2026); the 2nd reading of the private member's Artificial Intelligence (Consent and Misuse)
  Bill moved to 29 January 2027; still no Regulating for Growth Bill. New from the regulators:
  an ICO blog of 24 November 2026 with its expectations for consumer-facing agentic AI (guidance
  due in spring 2027), ICO statements on two product launches, a CMA form for consumer reports
  on personal AI agents, the ICO's call for evidence on agentic AI (8 October 2026, six themes),
  Ofcom's discussion paper on AI in telecoms markets (25 September 2026) and a DRCF joint letter
  of 16 November 2026 in which the ICO, Ofcom, the CMA and the FCA set out what they expect of
  firms before personal AI agents launch in the UK. Further additions: the automated
  decision-making provisions of Arts. 22A–22D UK GDPR (in force since 5 February 2026) with the
  ICO's draft guidance; the NCSC's interim advice on managing the cyber risk of agentic AI (20
  August 2026); the ICO's report on foundation model developers (8 October 2026); the CMA's two
  conduct requirements on Google search that cover generative AI (3 and 17 June 2026; compliance
  dates 3 and 17 December 2026); and two private members' bills — on bots, including AI agents,
  that access websites, and on software that models a person from personal data. Corrected: the
  DRCF joint statement of 30 October 2026 says that existing law applies to personal agents and
  that the regulators are working with Government on potential gaps in compliance — not that no
  new law is needed; the same wording was tightened on the CSA page.
- **[Switzerland](reference_ch_ai_data_protection.md)** — new: according to the Federal
  Council's [media release](https://www.admin.ch/de/newnsb/s2TQiUUjrA5D) of 28 October 2026, the
  opening of the consultation on the act implementing the Council of Europe AI Convention is
  **planned for spring 2027**; the 2025 decision had asked for the consultation draft by the end
  of 2026. BAKOM published a report on sectoral measures and a guide for an AI code for
  voluntary commitments, and is mandated until the end of March 2028 to develop the non-binding
  track; the Federal Office of Justice prepares the binding measures. Fedlex lists no
  consultation on AI among the 25 ongoing ones; no new EDÖB notice.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** — profile still draft v1; two new
  CSA publications (agentic offensive frameworks; standards and benchmarks for AI maturity);
  OWASP GenAI Data Security Best Practices v2, Parts 2 and 3. **[Berkeley
  CLTC](reference_berkeley_cltc.md)** — new white paper on a tabletop exercise on AI-enabled
  cybercrime (19 November 2026).
- **[ISO/IEC 42001](reference_iso_42001.md)** and **[ISO/IEC 23894](reference_iso_23894.md)** —
  both unchanged (edition 1, stage 60.60); SC 42 lists 55 projects under development; ISO/IEC CD
  25870 on AI incident reporting data moved to stage 30.60.
- **[Council of Europe AI Convention](reference_coe_ai_convention.md)** — treaty chart, status
  as of 4 December 2026: 21 signatories, two ratifications, not in force; the steering committee
  CDNET lists its third plenary for 6–8 April 2027. **[GDPR](reference_gdpr.md)** — unamended;
  added to the case law: the Advocate General's opinion of 15 October 2026 in C-568/25
  *Universal Versand* — excluding payment methods on the basis of a solely automated
  default-risk assessment can be a decision under Art. 22(1); an opinion, no judgment yet; also
  noted: the judgment of 5 November 2026 in C-205/25 on access under Art. 15 to data held by a
  supervisory authority. The Digital Omnibus data part still awaits a committee decision in
  Parliament; the EDPB published its final template for cross-regulatory cooperation agreements
  (2 December 2026). New anchor on Art. 32 and post-quantum cryptography: the FAQ on the EU
  roadmap says the transition helps ensure compliance with the GDPR; the GDPR itself names no
  algorithm and no date.
- **[Start page](index.md)** and **[Standards at a glance](at-a-glance.md)** — a notice on
  the move to post-quantum cryptography, with the US, industry, EU and UK statements, and links
  to the four pages that cover it.
- **Watched source list** — new targets: for the NIST AI RMF source the NIST CSRC news list,
  whose watch hint covers cryptography as well as AI; for the CRA source ENISA's certification
  page with the ECCG's Agreed Cryptographic Mechanisms; for DORA the Commission's page on
  post-quantum cryptography, the NCSC news feed and the G7 Cyber Expert Group's collection page;
  for the GDPR source the Court of Justice's InfoCuria list of opinions and decisions on the
  protection of personal data; for Switzerland the BAKOM page on AI, which links the Federal
  Council media releases, and the Fedlex list of ongoing consultations; for the UK six targets —
  the Parliament bills register, the ICO's news and consultation lists, the CMA's publications,
  the NCSC's topic list on AI and Ofcom's page on its approach to AI.

## 2026-11-12 — New page: GDPR for AI systems; EU AI Act: education and health sector sections, Art. 2(8) research-and-testing exclusion {#2026-11-12-eu-ai-act-art-28-research-and-testing-exclusion-celex-for-the-digital-omnibus}

**`baseline`** for the new page · **`substantive`** for the EU AI Act page (enriched, then
re-observed 2026-11-12) · **`substantive`** for the CRA, DORA and UK pages, **`editorial`** for the other eight (all eleven re-observed 2026-11-12)

- **[GDPR](reference_gdpr.md)** — thirteenth watched source, added as a baseline. Regulation
  (EU) 2016/679 as it applies to AI systems: how it and the AI Act fit together (AI Act
  Arts. 2(7), 4a, 26(9), 27(4), 59, 86), health data and other special categories (Art. 9),
  automated decisions (Art. 22), the DPIA (Art. 35), fines (Art. 83); EDPB Opinion 28/2024 and
  the consultation versions of Guidelines 02/2026 (anonymisation) and 03/2026 (web scraping for
  generative AI); CJEU C-634/21 and C-203/22; for Germany §§ 22 and 38 BDSG and the three DSK
  orientation aids on AI, including the one on RAG. Register pass via the Publications Office
  Cellar: the GDPR is unamended; the Digital Omnibus data part (COM(2025) 837) is a proposal —
  the Council's negotiating mandate of 21 October 2026 (document 14756/26) is set beside it
  point by point (definition of personal data, pseudonymisation, special categories in AI,
  legitimate interest for AI, Art. 22, breach notification, DPIA lists); 'awaiting committee
  decision' in Parliament; EDPB-EDPS Joint Opinion 2/2026 on it. Also: EDPB Guidelines 1/2024
  on legitimate interest, final as version 2.0 since 10 November 2026; the EDPB's consultation
  templates for DPIAs and for breach notification; the EDPB's 2027 coordinated enforcement
  topic, automated decision-making in recruitment; on the AI Act side EDPB-EDPS Joint Opinion
  1/2026 and EDPB Statement 3/2024, the ChatGPT taskforce report and the consultation version of
  Guidelines 1/2026 on scientific research. For Germany also the DSK list of
  processing operations requiring a DPIA (No. 11: AI that steers the interaction with data
  subjects or evaluates their personal aspects).
- **[EU AI Act](reference_eu_ai_act.md)** — re-observed. New law: **Commission Implementing
  Regulation (EU) 2026/2487** on AI regulatory sandboxes (OJ 11 November 2026, in force from
  1 December 2026) — common rules for application, the sandbox plan, the written proof and the
  exit report, which are not declarations of conformity but must be recognised across the
  Union. The Art. 50 guidelines now exist as Communication C(2026) 7702 final of 5 November
  2026 and are in the Official Journal since 12 November (C/2026/6005); compared with the text
  published on 20 July 2026, they are unchanged in substance. Added late — older than the
  last re-observation and not on the page before: the Commission's first **Art. 112 report**
  (COM(2026) 234, May 2026 — no proposal to amend Art. 5 or Annex III); the **EU KIDS Act
  proposal** (COM(2026) 681, September 2026 — obligations for AI companions and conversational
  chatbots that minors may access, enforced under the AI Act); a **German-language corrigendum
  to the Digital Omnibus** (29 September 2026, Art. 6(1b)) and the language-version corrigenda
  to the Act (none English; German: 9 October 2025, incl. Art. 3(40)); Implementing Regulation
  (EU) 2025/454 on the scientific panel (read in full: qualified alerts, requests for
  documentation, independence rules). Read and summarised: the seven Parliament resolutions the
  register lists as based on the Act, and the corrigenda of the other language versions —
  among them Art. 51(2) in Slovak and Swedish, where the 10²⁵ threshold had been printed as
  “1025”. No further harmonised standard; high-risk guidelines
  still a draft. Also three new in-depth sections.
  **[Education and vocational training](reference_eu_ai_act.md#education-and-vocational-training)**:
  Annex III point 3 as source text; the line between a tutor and a system that evaluates
  learning outcomes, drawn with the Commission's **draft** guidelines on high-risk
  classification (summative vs formative evaluation); the Art. 6(3) derogation and its
  profiling limit; the Art. 5(1)(f) emotion-inference ban with the examples of the
  Commission's guidelines on prohibited practices. **[Health and medical devices](reference_eu_ai_act.md#health-and-medical-devices)**:
  Art. 6(1) as source text, MDR and IVDR in Annex I Section A with the class table of
  MDCG 2025-6 / AIB 2025-1, the Omnibus changes (Arts. 2(13), 6(1a)–(1c), 43(3), 113), Annex III
  point 5(a), (c), (d), and the pending MDR/IVDR revision COM(2025) 1023 marked as a proposal
  ('awaiting committee decision' in Parliament; no Council general approach — progress report
  of 5 June 2026). **[Art. 2(8)](reference_eu_ai_act.md#research-and-testing-exclusion)**: research, testing and development
  before placing on the market or putting into service are outside the Act; the exclusion ends
  with putting into service, and testing in real-world conditions (Art. 3(57)) is not covered
  and follows Art. 60. The Digital Omnibus now carries its CELEX number **32026R1744**; its text
  confirms Art. 2(8) unchanged (it replaced Art. 2(2), 2(7), the first subparagraph of
  Art. 60(1) and Art. 60(2), and added Art. 2(13) and Art. 60a). Texts read in the Publications Office Cellar on 2026-11-12.
  Three checklist items added. **Correction:** the bias-detection ground for special-category
  data is the new **Art. 4a** — the Omnibus deleted Art. 10(5), which this page still named.
- **Corrections after a review of both pages against the sources, same day.** The AI Act opens
  **two** grounds for processing personal data, not one: Art. 4a and **Art. 59** (further
  processing inside a regulatory sandbox; Recital 140) — the two articles its Art. 2(7)
  reserves. Since the Omnibus, **Art. 60** on testing in real-world conditions also covers
  systems under Annex I Section A, and a new Art. 60a covers Section B products; the
  Art. 2(8) section had named Annex III only. In the Council mandate on the Digital Omnibus,
  recital 38 **keeps** the sentence on the less intrusive automated solution — it is already
  in the Commission's recital — and does not add it. Also: ISO/IEC 42001 Annex A.8 is
  information for interested parties; para. 63 of the DSK orientation aid is an example from
  medical diagnostics — for an approved medical device that meets the professional standard
  it names Art. 9(2)(h) with the treatment contract, consent only otherwise — and its wider
  application is marked as our reading; the glossary gives
  the MDCG's own expansion of *MDAI*; the draft high-risk guidelines link is labelled as
  part 3 (Annex III); Joint Opinion 1/2026 says the EDPB and the Commission *are working on*
  joint guidelines on the GDPR and the AI Act, where the page had said *announced*; the Art. 3(1)
  quotation ends with the semicolon of the legal text; five links point to their current addresses.
- **The other eleven pages reviewed against their sources and re-observed, same day.**
  **[CRA](reference_eu_cra.md):** the October register pass was incomplete. The CRA has been
  amended — Regulation (EU) 2025/327 (EHDS), Art. 104, replaces Art. 13(4) and Art. 31(3) and
  inserts Art. 32(5a); Commission Delegated Regulation (EU) 2025/1535 (exclusion for
  L-category vehicles, Art. 2(5)) predates Delegated Regulation 2026/881, which the page had
  called the first delegated act; Commission Implementing Regulation (EU) 2025/2392 gives the
  technical description of the Annex III and IV categories (Art. 7(4)); the register holds
  eight corrigenda, the one of 2 July 2025 correcting Art. 64(10); the proposal COM(2026) 590
  would delete Art. 5. ENISA's joint statements of 21 October and 4 November 2026 both point
  manufacturers to the Art. 14 reporting duty.
  **[DORA](reference_dora.md):** the ESAs' annual incident report rests on Art. 22(2), not
  Art. 19; JC 2026 25 speaks of the 2027 Oversight Plan and of embedding AI-related risks into
  the Oversight Examination Methodology; four corrigenda are dated 2025, not three; added the
  Digital Omnibus proposal COM(2025) 837, Art. 8, which would route Art. 19 incident reporting
  through a single entry point (Council mandate: a national entry point).
  **[UK](reference_uk_ai_white_paper.md):** applications to the Advisory AI Growth Lab for
  legal services **closed on 23 October 2026** — the page had still called it open; the Cyber
  Security and Resilience Bill is listed for Commons consideration of Lords amendments on
  24 November 2026.
  **[NIST AI RMF](reference_nist_ai_rmf.md):** the Q4 2026 date for an AI Agent
  Interoperability Profile is reported by the CSA draft, not stated by NIST; IR 8596 is an
  Initial Preliminary Draft. **[Switzerland](reference_ch_ai_data_protection.md):** the
  Summary now counts two ratifications of CETS 225, as the rest of the page already did.
  **[CSA Agentic Profile](reference_csa_agentic_profile.md):** the OWASP GenAI LLM Top 10 2026
  is dated 4 August 2026 on its title page; OWASP's *Securing Agentic Applications V2*
  (10 November 2026) added; the CSA review of *The Six Pillars of MCP* has closed.
  Unchanged on re-observation: [ISO/IEC 42001](reference_iso_42001.md) and
  [ISO/IEC 23894](reference_iso_23894.md) (SC 42 now lists 54 items under development),
  [NIST ITL](reference_nist_itl_landscape.md), [Berkeley CLTC](reference_berkeley_cltc.md) and
  [CETS 225](reference_coe_ai_convention.md) (treaty chart as of 12 November 2026: two
  ratifications, not in force). Links that redirected now point to their current addresses, and so do the source register's watch targets for NIST (news list, ITL programme, standards page) and CLTC (research library); the ARIA target moved from a GitHub repository address that returns 404 to NIST's ARIA programme page, and `ai-challenges.nist.gov` was added to the source-domain allowlist.
- Overview pages, glossary (four terms), navigation and source register updated for the new page;
  the source register now watches the EDPB documents, news and consultation lists and the DSK list
  of orientation aids — `edpb.europa.eu` and `datenschutzkonferenz-online.de` added to the
  source-domain allowlist.

---

## 2026-11-08 — UK: first statutory hook for AI agents (Cyber Security and Resilience Bill); CSA APAS

**`substantive`** — two pages re-observed (`last_observed_at` 2026-11-08 on the UK and CSA
pages; all other pages keep 2026-10-30)

- **[UK AI White Paper](reference_uk_ai_white_paper.md)** — **`substantive`**: DSIT added the
  factsheet *Agentic AI resilience measures* (2026-11-03) to the Cyber Security and Resilience
  (Network and Information Systems) Bill: after Royal Assent and consultation, secondary
  legislation is to introduce four measures on agentic loss of control for NIS-regulated
  entities — security and resilience requirements (agent monitoring, agent risk assessments),
  affected-party notification, evidence preservation, ministerial post-incident review powers.
  The Bill passed Lords third reading on 2026-11-02 and is at Commons consideration of Lords
  amendments. Still no Regulating for Growth bill in the register.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** — `editorial`: CSA *Autonomous
  Pentest Assurance Standard (APAS)* (2026-11-04); OWASP *GenAI Data Security Best Practices v2,
  Part 1* (2026-11-03); peer reviews on MCP and agent authorisation still open; cross-reference to
  the UK factsheet.

Registers checked for the other ten pages on 2026-11-08 without change: Cellar views of the AI
Act, DORA and CRA; Commission AI pages (last updates unchanged); CETS 225 treaty chart (status as
of 2026-11-08: 2 ratifications, 19 signatures); NIST news list and AI RMF landing page; ISO
catalogue and SC 42 programme; Bundeskanzlei regulation page; EBA and ENISA news; CLTC library.

---

## 2026-10-30 — October re-observation of all twelve pages: first AI Act harmonised standard, second CETS 225 ratification, NIST renamed to "super intelligence"

**`substantive`** — every page re-observed against at least one register
(news list, legal register or treaty chart; EUR-Lex views resolved through the
Publications Office Cellar, `admin.ch`, `iso.org` and `coe.int` read in the
browser); all twelve pages carry `last_observed_at` 2026-10-30.

- **[EU AI Act](reference_eu_ai_act.md)** — **`substantive`**: Commission
  Implementing Decision (EU) 2026/2274 (2026-10-12, OJ 2026-10-14) publishes the
  reference of **EN 18286:2026** — *Artificial intelligence — Quality management
  system for EU AI Act regulatory purposes* — the **first harmonised standard**
  under Art. 40, giving a presumption of conformity with the Art. 17 QMS
  requirements it covers; it layers on ISO/IEC 42001, which itself stays
  un-harmonised. Governance trail added: AI Board ninth meeting (2026-09-17),
  AI Scientific Panel special meeting on loss-of-control incidents (2026-10-09;
  the AI Office has requested serious-incident reports and sent requests for
  information on security practices), AI Office report on external-evaluator
  requirements (2026-10-21). High-risk classification guidelines still a draft.
  Register note: the harmonised-standard decision is *based on* Reg. (EU)
  No 1025/2012 and only *cites* the AI Act, so EUR-Lex's "all documents based
  on this act" view does not list it — the Commission news list did.
- **[ISO/IEC 42001](reference_iso_42001.md)** — **`substantive`**: ISO text
  unchanged (edition 1, stage 60.60); SC 42 work programme shows a new
  ISO/IEC AWI 42003 (implementation guidance for 42001) and ISO/IEC 42105
  (human oversight) at stage 60.00; the EN 18286 relationship recorded.
  **[ISO/IEC 23894](reference_iso_23894.md)** — `editorial`: unchanged; risk-
  adjacent items in the pipeline (DTS 25568 generative-AI risks, CD 25870
  incident-reporting data elements) noted.
- **[Council of Europe AI Convention (CETS 225)](reference_coe_ai_convention.md)**
  — **`substantive`**: **Bosnia and Herzegovina ratified on 2026-10-28**, the
  first Council of Europe member state — the chart (status as of 2026-10-30)
  now shows 21 signatories and two ratifications; still not in force (three
  more needed, two of them by member states). CDNET's second plenary
  (2026-10-21/23) adopted two HUDERIA Model components. The Swiss and UK pages,
  the at-a-glance table and `llms.txt` follow the new count.
- **[NIST AI RMF](reference_nist_ai_rmf.md)** and
  **[NIST ITL landscape](reference_nist_itl_landscape.md)** — **`substantive`**:
  the framework is unchanged (RMF 1.0 still under revision, no draft, no new
  number), but under **Executive Order 14434** (2026-09-29, 91 FR 63129) NIST
  renamed its AI pages to "super intelligence (SI)": `nist.gov/artificial-intelligence`
  redirects to `/super-intelligence`, CAISI is now CAISSI, the ITL AI Program
  and AI Standards pages moved to new URLs (updated 2026-09-30). New
  companions: **Key Practices for Incident Readiness and Response in SI
  Training and Evaluation** (CAISSI/NSA SISC/CISA, 2026-10-16), the
  **TEVV-Athlon Framework NIST AI 200-2 ipd** (comments closed 2026-10-06),
  SP 1353 ipd on AI for CSF 2.0 analysis, the ITL webinar on an agentic NVD
  enrichment workflow (2026-09-17). IR 8596 and AI 300-1 remain drafts.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** —
  **`substantive`**: profile still draft v1; CSA peer reviews on
  *Authorization of Agents*, *The Six Pillars of MCP* and the *AARM
  Benchmarking Framework*, the published *Frontier Ready Assessment Framework*
  (2026-10-08); OWASP *Exploit Roundup Q3 2026* (2026-10-08), *GenAI Red
  Teaming Manual v1.0* (2026-10-20), *LLM Exploit Generation Guide 2.0*
  (2026-10-27); cross-tracked NIST incident-readiness practices and the UK
  CMA/DRCF agentic-economy guidance.
- **[UK AI White Paper](reference_uk_ai_white_paper.md)** — **`substantive`**:
  Parliament's bills register shows no Regulating for Growth Bill as of
  2026-10-30 (private member's *Artificial Intelligence (Consent and Misuse)
  Bill*, 1st reading 2026-10-20); CMA guidance on using AI agents under
  consumer law updated 2026-10-30 with the DRCF joint statement on an agentic
  economy (CMA, FCA, ICO, Ofcom: existing frameworks apply to personal AI
  agents; autonomy does not diminish the deployer's responsibility).
- **[EU Cyber Resilience Act](reference_eu_cra.md)** — **`substantive`**:
  register pass added Commission Delegated Regulation (EU) 2026/881 (grounds
  for delaying dissemination of notifications, Art. 16; in force 2026-05-10),
  the Commission's implementation guidance of 2026-07-27 and two
  language-version corrigenda (DE 2026-08-06, SL 2026-10-09); no amendment.
- **[DORA](reference_dora.md)** — `editorial`: no new act in the register;
  ESAs Autumn 2026 risk update (2026-09-23: non-EEA ICT dependencies,
  AI-enabled attacks) and Joint Committee work programme 2027 (2026-10-13).
- **[Switzerland](reference_ch_ai_data_protection.md)** — `editorial`:
  consultation draft still due end of 2026; EDÖB/BACS Cyber Security Month
  notice on generative AI at work (2026-10-16); DSG consolidation unchanged.
- **[Berkeley CLTC](reference_berkeley_cltc.md)** — `editorial`: blog post on
  three tabletop exercises about AI-enabled cybercrime (2026-10-20); the
  publications list now lives at `/research/research-library/`.

Watch configuration: `sources/literature-watch.yaml` gains watch-hints for the
NIST URL moves, the CLTC redirect and the harmonised-standard register gap; no
source added or removed.

---

## 2026-09-21 — EU Cyber Resilience Act added as the twelfth watched instrument

**`substantive` — new page**

- **[EU Cyber Resilience Act (CRA)](reference_eu_cra.md)** — Regulation (EU)
  2024/2847, the EU's binding product-cybersecurity law for hardware and
  software with digital elements, added ten days after its first operational
  obligation went live: since **11 September 2026** manufacturers must report
  actively exploited vulnerabilities and severe incidents under Art. 14
  (24-hour early warning, 72-hour notification, final report) through ENISA's
  **Single Reporting Platform**, launched the same day. Full application —
  essential requirements, conformity assessment, CE marking, the five-year
  support period, penalties up to EUR 15 million or 2.5 % of worldwide turnover —
  follows on **11 December 2027**, when the reporting duty also extends to
  open-source software stewards (Art. 24(3)). The page is tracked here for
  **Art. 12**: a high-risk AI system that is also a product with digital
  elements meets the AI Act's Art. 15(1) cybersecurity duty by meeting the CRA's
  Annex I, assessed once under the AI Act's Art. 43 procedure. Sources: EUR-Lex,
  the Commission's CRA and CRA-reporting pages, ENISA.

**`editorial` — cross-references on existing pages** (the EU AI Act page and
the CETS 225 treaty chart were fully re-observed and carry `last_observed_at`
2026-09-21; all other pages keep 2026-09-05)

- **[EU AI Act](reference_eu_ai_act.md)** — **`substantive`**: Commission
  Implementing Regulation (EU) 2026/1755 (2026-07-20) added — the procedures
  for Art. 92 GPAI evaluations and Art. 101 fining proceedings, with interim
  measures; the press-reported first Art. 91 requests for information
  (2026-09-01) are noted as reported, not primary-verified. Plus the new anchor
  for the CRA Art. 12 bridge to Art. 15/43 and the parallel Art. 73 / CRA
  Art. 14 reporting clocks; Art. 15 row of the cross-framework mapping
  annotated.
- **[DORA](reference_dora.md)** — new anchor on the parallel CRA Art. 14 duty
  for financial entities that ship their own software products, and the EBA's
  final **Guidelines on third-party risk management** (2026-09-18, aligned with
  DORA, ICT and non-ICT arrangements for critical or important functions,
  two-year transition) as the governance layer around DORA's ICT third-party
  rules. *Corrected on 28 December 2026: the Guidelines cover non-ICT services
  and exclude ICT services covered by DORA — see the
  [entry of that day](changelog.md#2026-12-28-dora-eba-guidelines-on-non-ict-services-register-of-information-nis-2-and-payment-services-gdpr-ai-training-smart-glasses-and-reg-eu-20252518-eu-ai-act-art-77-dated-mandates-and-art-5).*
- **[Berkeley CLTC](reference_berkeley_cltc.md)** — new AI Security Initiative
  report *Closing Gaps Across the Ecosystem* (2026-09-15) on AI-powered
  nonconsensual intimate images and CSAM, with a four-layer ecosystem model and
  regulatory recommendations.
- Re-checked on 2026-09-21 with no change found: NIST AI RMF and companions
  (IR 8596 still a draft, no AI RMF 2.0 announcement), NIST ITL landscape, CSA
  Agentic Profile (still draft v1 of 2026-03-27), ISO/IEC 42001 and 23894
  catalogue entries, UK (Regulating for Growth Bill not yet introduced),
  Switzerland (consultation draft still due end of 2026), the EU AI Act's
  Commission pages (latest dated items 2026-08-31), and the CETS 225 treaty
  chart (status as of 2026-09-21: 21 signatures, one ratification, not in
  force — unchanged).
- Glossary: *CRA*, *actively exploited vulnerability*, *product with digital
  elements*, *SBOM*. Watch list: `eu_cra` with four targets (EUR-Lex ELI,
  Commission CRA and CRA-reporting pages, ENISA SRP hub); `enisa.europa.eu`
  added to the source-domain allowlist.
- Site plumbing: the watch contract now distinguishes target kinds (document,
  landing page, news feed, legal search), marks sources whose successor would
  appear under a new identifier and requires a `watch_hint` on their targets;
  every source gained a news-feed or legal-search target (`docs/adapter-contract.md`,
  schema and watch list updated; allowlist extended by the EBA, ESMA, EIOPA and
  OWASP GenAI hosts). The home page's "Last updated" line and its `dateModified`
  now show the newest `last_observed_at` of any watched page instead of the
  commit date of the home page itself. New social-preview card (`assets/og-image.png`)
  in the visual family of the Auditable Modular RAG card: the library as the subject, the
  author bottom right; source in `docs/og-card.html`.

---

## 2026-09-15 — NIST token guidance final; NCCoE agent-identity paper tracked

**`editorial`** — two additive source entries, no page fully re-observed
(`last_observed_at` stays 2026-09-05):

- **[NIST ITL landscape](reference_nist_itl_landscape.md)** — NIST and CISA
  published the final **NIST IR 8587**, *Protecting Tokens and Assertions from
  Forgery, Theft, and Misuse* (15 September 2026). It is identity-and-access
  guidance, not an AI standard; it is tracked because §1.1.1 brings AI agents
  that use signed tokens into scope and names agent-specific access risks as a
  gap for further guidance.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** — added the NIST
  NCCoE concept paper *Accelerating the Adoption of Software and AI Agent Identity
  and Authorization* (draft, 5 February 2026; comments closed 2 April 2026) as the
  standards-based identity layer beneath the profile's agent-authority controls,
  with IR 8587 as the token baseline.

---

## 2026-09-05 — September refresh: every standard re-observed, Switzerland and the Council of Europe Convention added

The library grew from nine watched instruments to eleven and every existing
page was re-observed twice: first against the primary sources, then against the
supervisors' and governments' news pages, which is where most of the
July–September developments had appeared. All pages now carry
`last_observed_at` **2026-09-05**.

**`version_bump`** — **ISO/IEC 42001** now also exists as **EN ISO/IEC 42001:2026**
(CEN/CENELEC JTC 21, published 18 March 2026, identical adoption; corroborated
through the UNI national adoption, in force 30 July 2026) — the vehicle for any
future harmonised-standard citation under the AI Act; not cited as such yet, and
no JTC 21 deliverable has been cited in the Official Journal.

**`substantive` — two new pages**

- **[Switzerland — AI regulation and data protection](reference_ch_ai_data_protection.md)**
  is the **tenth watched instrument** and the first Swiss one: the
  technology-neutral DSG applied directly to AI by the EDÖB (notice of
  9 November 2023, updated 8 May 2025), the Federal Council's sectoral decision
  of 12 February 2025, the signature of the Council of Europe AI Convention on
  27 March 2025, the soft-law track of February 2026, the EDÖB activity report
  2025/26, and the consultation draft due by the end of 2026 (prepared by the
  Federal Office of Justice within the EJPD). Sources: Fedlex, EDÖB, Federal
  Chancellery, BAKOM, the CoE treaty chart and the EU Official Journal.
- **[Council of Europe AI Convention (CETS 225)](reference_coe_ai_convention.md)**
  is the **eleventh** and the first international treaty here: adopted
  17 May 2024, opened for signature 5 September 2024, read article by article
  from the text published in OJ L 2026/1081 (scope and the Art. 3(1)(b)
  private-actor declaration, the Chapter III principles, remedies, the Art. 16
  risk and impact management framework, Art. 26 oversight, Art. 30 entry into
  force). The treaty chart **as of 5 September 2026 shows 21 signatures and one
  ratification — the EU on 15 May 2026 — so the Convention is not in force**.
  Implementation paths: the EU exclusively through the AI Act (Council Decision
  (EU) 2026/1080), Switzerland through sector laws, the UK signature only.

**`substantive` — every existing page re-observed**

- **[EU AI Act](reference_eu_ai_act.md)** — Commission soft law caught up with
  Art. 50: final transparency guidelines (20 July 2026), the opinion on the Code
  of Practice on AI-generated content (9 July 2026), **draft** high-risk
  classification guidelines (19 May 2026, still under consultation). Enforcement
  by the AI Office and national authorities began **2 August 2026**, with a first
  list of more than 180 signatories of the AI-generated-content code and the
  complaints, whistleblower and GPAI downstream-provider channels live.
- **[NIST AI RMF](reference_nist_ai_rmf.md)** — NIST states that **AI RMF 1.0 is
  being revised** under the White House AI Action Plan (no date). Companions
  captured: AI 100-4 (synthetic content), IR 8596 iprd (Cyber AI Profile, draft),
  the concept note for a critical-infrastructure profile (7 April 2026), the
  **CAISI AI Agent Standards Initiative** (17 February 2026) and the zero draft
  NIST AI 300-1 ipd on public-facing AI documentation (July 2026).
- **[DORA](reference_dora.md)** — the ESAs designated the first **critical ICT
  third-party providers** on 18 November 2025 (Art. 31 added as an anchor), then
  addressed AI directly in joint statement **JC 2026 25** (31 July 2026) and
  published their **first annual major-incident report** (3 June 2026).
- **[UK AI White Paper](reference_uk_ai_white_paper.md)** — the **Advisory AI
  Growth Lab for legal services** was announced on 8 June 2026 and has been open
  for applications since 3 August 2026; the King's Speech of 13 May 2026 brought
  the **Regulating for Growth Bill** with statutory sandboxing powers and
  cross-cutting AI sandboxes — but **no AI bill**.
- **[CSA Agentic Profile](reference_csa_agentic_profile.md)** — CSA's
  research-note series on NIST's AI Agent Standards Initiative (March–April 2026)
  around a profile that is still a draft; OWASP *State of Agentic AI Security &
  Governance* **v2.01** (June 2026) supersedes v1.0, the **GenAI LLM Top 10 2026**
  followed on 3 August 2026, and the **Agent Control Standard** and framework
  crosswalk were announced on 2 September 2026.
- **[Berkeley CLTC](reference_berkeley_cltc.md)** — *Evaluation of Frontier AI
  Company Practices* using the GPAI profile v1.2 (April 2026), AIxCyber Threat
  Scenarios 2027–2029 (May), AgentWatch (June) and AI Risk Governance for
  Investors and Corporate Boards (August 2026).
- **[NIST ITL landscape](reference_nist_itl_landscape.md)** — the CAISI
  initiative, the AI 300-1 zero draft and the January 2026 report on measuring
  standards effectiveness; no newer landscape briefing than 6 March 2026.
- **[ISO/IEC 23894](reference_iso_23894.md)** — re-observed, unchanged
  (1st edition, 2023).

**`editorial`** — The Convention's ratification status is from now on stated
**only** on its own page; Switzerland, the EU AI Act and the UK pages link there
instead of repeating counts. Sources allow-list extended to `admin.ch`
sub-domains, `coe.int` and `rm.coe.int`; the NIST Playbook target corrected to
the AI Resource Center (the ARIA repository is a different NIST programme);
glossary, home, at-a-glance, `llms.txt`, navigation and the source manifest
updated for both new pages. Site plumbing, no content change: the discovery
metadata was rebuilt — per-page JSON-LD with a typed `about` node and the
observation date as `dateModified`, an `ItemList` of every page on the home
page, Dublin Core tags, and machine-readable alternates (Markdown source,
`llms.txt`, sitemap) so AI answer engines can read the library directly.

---

## 2026-08-02 — EU AI Act: Digital Omnibus in force; page expanded

**`version_bump`** — The *Digital Omnibus on AI* was adopted on 8 July 2026,
published in the Official Journal on 24 July 2026 as
**[Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)**
and **entered into force on 27 July 2026**. The
[EU AI Act](reference_eu_ai_act.md) page now reflects the amended law instead
of the May provisional agreement: stand-alone **Annex III** high-risk
obligations move to **2 December 2027**, **Annex I** product-embedded AI to
**2 August 2028**, the Art. 50(2) machine-readable marking of synthetic content
gets a grace period until 2 December 2026 for systems already on the market,
the new Art. 5 CSAM/NCII prohibition applies after a transition ending
2 December 2026, and the national sandbox deadline moves to 2 August 2027.
Art. 50 transparency duties themselves apply from 2 August 2026 as originally
scheduled; GPAI rules are unchanged.

With the timeline now settled, the page was expanded in the same update: an
**application-timeline table** (Art. 113 as amended, from the 2025
prohibitions through the Art. 111 legacy transitions — GPAI models by 2027,
public-authority systems by 2030, large-scale IT systems by end-2030), an "In
depth" section on **machine-readable transparency** (Art. 50(2) + the
Recital 133 technique families — watermarks, metadata identification,
cryptographic provenance proofs, logging, fingerprints), a **Penalties**
section (Art. 99 fine bands + Art. 101 GPAI fines), a **soft-law section**
(GPAI Code of Practice, Commission guidelines on prohibited practices and the
AI-system definition), **Art. 26 deployer duties**, **Art. 40 harmonised
standards** (presumption of conformity — the standards delay behind the
deferral), **Art. 72/73** post-market monitoring and serious-incident
reporting, a **governance anchor** (AI Office · AI Board · national
market-surveillance authorities, Arts. 64/65/70), and an **ISO/IEC 23894
column** plus Art. 11/12/72 rows in the Cross-Framework Mapping — all terms
and links with tooltips per the site convention. Also updated:
[Standards at a glance](at-a-glance.md), the home page and `llms.txt`.

## 2026-06-17 — Tooltips on every Key Section term & link

Completed tooltip coverage on the remaining pages. ISO/IEC 42001 (Clauses 4–10,
Annex A–D) and ISO/IEC 23894 (Clauses 4–6, Annex A–C) now carry per-page hover
definitions (kept page-local to avoid the "Annex B" cross-standard collision).
Every linked Key Section entry — EU AI Act articles, DORA articles, UK principles,
Berkeley CLTC papers and NIST ITL pages — now shows an explanatory tooltip on
mouseover of the link itself, in addition to the existing term glossary.

## 2026-06-16 — Key-term tooltips + source links

Added hover/focus **tooltips** for ~27 key terms (defined once in a shared
glossary, shown wherever a term appears) and expanded each definition. **Linked**
the Key Sections, Audit-Relevant Anchors and Cross-Framework Mapping entries to
their direct sources: EU AI Act articles/annexes (artificialintelligenceact.eu),
DORA articles, NIST functions (AIRC Playbook), UK principles (gov.uk) and the
CSA/Berkeley pages. ISO clauses are paywalled, so those cells point to the ISO
catalogue rather than fabricated deep links.

## 2026-06-16 — Deeper own-words explainers

Expanded the five lighter pages — [ISO/IEC 42001](reference_iso_42001.md),
[ISO/IEC 23894](reference_iso_23894.md), [CSA Agentic Profile](reference_csa_agentic_profile.md),
[Berkeley CLTC](reference_berkeley_cltc.md) and [NIST ITL Landscape](reference_nist_itl_landscape.md)
— with an "In depth (in our own words)" section. These explain the concepts in
our own words (no verbatim text), so the paywalled/licence-restricted standards
gain depth without reproducing any provider wording.

## 2026-06-16 — New pages + SEO/GEO

Added three pages: **[Standards at a glance](at-a-glance.md)** (comparison of all
nine), a consolidated **[Glossary](glossary.md)**, and an applied
**[AI audit for enterprise CMS](ai-audit-for-cms.md)** guide. SEO/GEO:
`robots.txt` (search + AI crawlers, sitemap) and JSON-LD structured data
(Person · WebSite · ProfessionalService) on the home page.

## 2026-06-16 — Fact-check pass & corrections

Intensive accuracy review of all nine pages (dates, versions, article/clause
numbers, verbatim quotes, licences), cross-checked via web sources and an
independent verifier. Corrections made: **ISO/IEC 42006** is **published
(42006:2025)**, not a draft; the CLTC **"Intolerable Risk Threshold
Recommendations"** is **February 2025**, not January 2025; the **CSA Agentic
Profile** draft date softened to "early 2026" (public page dated April 2026).
All four verbatim "Source text" quotes (NIST, EU AI Act, DORA, UK) confirmed
against their primary sources.

## 2026-06-16 — Plain-language explainer + licence layer

Each page gained an **"In plain language"** explainer (our own words, not the
normative text), a **Key terms** glossary, and a **"Provenance & licence"** box.
Per-source `license` + `reproduction` tiers were added to the schema and seed
(public-domain / open-attribution / share-alike-noncommercial / facts-and-quotation
/ proprietary-metadata-only) so reproduction stays within each provider's licence.
No change to any underlying standard.

## 2026-06-16 — Library depth enrichment

All nine reference pages gained an **Auditor Checklist** (evidence-oriented
checks) and a **Cross-Framework Mapping** (indicative cross-references to NIST /
ISO / EU AI Act / OWASP). No change to any underlying standard — an editorial
depth pass on the baseline. Future entries here track *standard* changes only.

## 2026-06-16 — Initial baseline

First baseline snapshot of all five watched standards. Each reference page was
hand-authored from current primary sources and the local research library,
pending the first automated routine run.

| Standard | Severity | Note |
| -------- | -------- | ---- |
| [NIST AI RMF](reference_nist_ai_rmf.md) | baseline | AI RMF 1.0, GenAI Profile 600-1, Adversarial ML 100-2e2025. Agentic Profile noted as forthcoming (~Q4 2026). |
| [EU AI Act](reference_eu_ai_act.md) | baseline | Base regulation + **2026-05-07 Digital Omnibus** provisional agreement (high-risk deferral to 2027/2028), pending OJ publication. |
| [ISO/IEC 42001](reference_iso_42001.md) | baseline | 2023 1st edition current; ISO/IEC 42006:2025 (cert-body requirements) at DIS stage. |
| [CSA Agentic Profile](reference_csa_agentic_profile.md) | baseline | Lab Space draft v1 (2026-03-27) + CSA 2026 catastrophic-risk / AICM / STAR-for-AI programme. |
| [Berkeley CLTC](reference_berkeley_cltc.md) | baseline | Cyber-threat thresholds white paper (2026-01-22) + intolerable-risk recommendations (2025-01). |
| [ISO/IEC 23894](reference_iso_23894.md) | baseline | 2023 1st edition; AI risk-management guidance, companion to ISO/IEC 42001 and ISO 31000. |
| [UK AI White Paper](reference_uk_ai_white_paper.md) | baseline | 2023 pro-innovation White Paper (CP 815) + 2024 response; AI Growth Lab consultation (Oct 2025 → Jan 2026). |
| [DORA](reference_dora.md) | baseline | Reg. (EU) 2022/2554, applies since 2025-01-17; five pillars + ICT third-party oversight (AI vendor resilience). |
| [NIST ITL Standards Landscape](reference_nist_itl_landscape.md) | baseline | ITL AI program landscape, anchored to the 2026-03-06 AI Standards Landscape webinar. |
