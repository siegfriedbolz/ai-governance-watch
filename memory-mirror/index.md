---
title: AI Governance Watch
description: "A continuously-watched reference library of AI governance standards — NIST AI RMF, EU AI Act, ISO/IEC 42001 & 23894, the GDPR, DORA, the EU Cyber Resilience Act, Swiss DSG/EDÖB, the Council of Europe AI Convention (CETS 225), CSA Agentic Profile, Berkeley CLTC — by Siegfried-Thor Bolz, Enterprise AEMaaCS architect & AI risk auditor near Munich, Germany."
keywords: "AI Risk Auditor, AI Governance, AI Compliance, CMS AI Audit, AI audit for enterprise CMS, EU AI Act, GDPR, DSGVO, NIST AI RMF, ISO/IEC 42001, ISO/IEC 27001, ISO/IEC 23894, DORA, Cyber Resilience Act, CRA, OWASP LLM & Agentic Top 10, MITRE ATLAS, CSA Agentic Profile, Berkeley CLTC, Adobe Experience Manager, AEMaaCS, AEM Exit, Headless CMS, RAG, Vertex AI, Cybersecurity, Siegfried-Thor Bolz"
---

# AI Governance Watch

<p class="sb-updated" hidden>Last updated: <span class="js-updated"></span><span class="sb-observed" hidden> · Last observation pass: <span class="js-observed"></span></span></p>

A continuously-watched, **PR-gated reference library** of the AI governance
standards an external AI risk auditor has to keep current. Each standard has
its own page with a short, audit-oriented summary, a plain-language explainer,
the clauses you would cite, and a rolling log of what changed. Every page traces
back to a verifiable observation of a public source at a documented point in time.

> Built and maintained by **[Siegfried-Thor Bolz](https://www.siegfried-bolz.de)** —
> Enterprise **Adobe Experience Manager (AEM / AEMaaCS) architect & developer** and
> **AI risk auditor**, near Munich, Germany. *"Most compliance auditors don't read
> code. I do."*
> [Website](https://www.siegfried-bolz.de) ·
> [LinkedIn](https://www.linkedin.com/in/sbolz/) ·
> [GitHub](https://github.com/siegfriedbolz/ai-governance-watch)

!!! warning "In focus: the move to post-quantum cryptography (December 2026)"
    On 2 December 2026 the US Office of the National Cyber Director, the NSA and CISA
    stated that US AI companies had disclosed discoveries that impact the security of
    some cryptography in use — in their assessment not an immediate and widespread
    threat — and said it is incumbent on industry and government to work together to
    upgrade digital infrastructure expeditiously ([joint
    statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)).
    The NSA advises owners, operators and vendors of national security systems to
    accelerate the transition to post-quantum cryptography immediately ([press
    release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)).
    Nine technology companies, among them Amazon, Anthropic, Apple, Google, Microsoft
    and OpenAI, support the US guidance to move to the algorithms in NIST's post-quantum
    standards ([joint
    statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)).
    On 5 December Anthropic and OpenAI added that their researchers had separately found
    weaknesses in some of the cryptography that protects the internet, that these
    findings do not affect NIST's post-quantum standards and are not an immediate threat
    to the public, and that both companies are bringing forward the migration of their
    own systems to the first half of 2027
    ([statement](https://www.anthropic.com/news/joint-statement-cryptography)).

    In the EU, the Member States' [coordinated
    roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography)
    recommends initial national transition roadmaps by the end of 2026 and the
    transition of high-risk use cases by the end of 2030 (Commission [policy
    page](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography));
    the Commission's [Quantum Act
    proposal](https://digital-strategy.ec.europa.eu/en/library/proposal-quantum-act) of
    25 November 2026 would oblige the Member States to implement their commitments under
    that roadmap and to report their preparedness — a proposal, not law; and the EU
    certification list of agreed cryptographic mechanisms, [version
    3.0](https://certification.enisa.europa.eu/publications/eucc-guidelines-cryptography_en)
    of December 2026, lists post-quantum algorithms as recommended, the lattice-based
    ones combined with a classical mechanism. The UK NCSC says organisations with
    high-value data, critical systems or complex technical dependencies should work
    towards its timelines, completing the highest-priority actions by 1 January 2031
    ([statement](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)).

    **Where this library covers it:** [DORA](reference_dora.md) — the rule that
    cryptography must be changeable, with the EU, UK and G7 roadmaps for the financial
    sector; [NIST ITL landscape](reference_nist_itl_landscape.md) — NIST's post-quantum
    standards and the US federal deadlines; [Cyber Resilience Act](reference_eu_cra.md)
    — cryptography in products and the EU list of agreed mechanisms;
    [GDPR](reference_gdpr.md) — Art. 32 for personal data that must stay confidential
    for years.

!!! tip "How to use this library"
    New here? Start with **[Standards at a glance](at-a-glance.md)** to compare
    all thirteen, or browse the **[glossary](glossary.md)**. Use the **search** (top
    of the page, or press `/`) to look across every standard at once. Open a
    standard to read its summary and audit anchors, and check the
    [changelog](changelog.md) to see what changed recently.

## Watched standards

### Frameworks & management systems

<div class="grid cards" markdown>

-   **[NIST AI RMF](reference_nist_ai_rmf.md)**

    ---

    The GOVERN / MAP / MEASURE / MANAGE framework, the GenAI Profile (600-1),
    and the Playbook. Voluntary, widely adopted, the common backbone.

-   **[ISO/IEC 42001](reference_iso_42001.md)**

    ---

    The first certifiable AI Management System (AIMS) standard, plus the
    surrounding 42000-series (incl. 42006 for certification bodies).

-   **[ISO/IEC 23894](reference_iso_23894.md)**

    ---

    Guidance on AI risk management — the "how" companion to ISO/IEC 42001 and
    ISO 31000.

</div>

### Regulation & law

<div class="grid cards" markdown>

-   **[EU AI Act](reference_eu_ai_act.md)**

    ---

    Regulation (EU) 2024/1689 — risk tiers, high-risk obligations, GPAI rules,
    and the Digital Omnibus (Reg. (EU) 2026/1744, in force since 27 July 2026)
    that moved the high-risk deadlines to 2027/28; first harmonised standard
    (EN 18286:2026, Art. 17 QMS) cited in the Official Journal on 14 Oct 2026.

-   **[GDPR — data protection for AI](reference_gdpr.md)**

    ---

    Regulation (EU) 2016/679 as it applies to AI systems: legal basis, health
    data and other special categories (Art. 9), automated decisions (Art. 22),
    the DPIA (Art. 35) and its link to the AI Act — with the EDPB's AI
    guidance and the German DSK orientation aids, incl. the one on RAG.

-   **[UK AI White Paper](reference_uk_ai_white_paper.md)**

    ---

    The UK's principles-based, sector-led "pro-innovation" approach (2023 White
    Paper + 2024 response), now evolving toward regulatory sandboxes.

-   **[DORA](reference_dora.md)**

    ---

    The EU Digital Operational Resilience Act — ICT and third-party resilience
    for finance; relevant to AI vendor and outage risk.

-   **[EU Cyber Resilience Act (CRA)](reference_eu_cra.md)**

    ---

    Regulation (EU) 2024/2847 — product cybersecurity for hardware and software
    with digital elements. Vulnerability and incident reporting live since
    11 Sep 2026 (ENISA platform); full application 11 Dec 2027; Art. 12 is the
    cybersecurity bridge to the AI Act's high-risk regime.

-   **[Switzerland — AI & data protection](reference_ch_ai_data_protection.md)**

    ---

    No Swiss AI act yet: the technology-neutral DSG applied to AI by the EDÖB,
    the Federal Council's sectoral decision (2025), and the ratification path
    for the Council of Europe AI Convention — consultation planned for spring 2027.

-   **[Council of Europe AI Convention (CETS 225)](reference_coe_ai_convention.md)**

    ---

    The first binding international AI treaty (2024): obligations on states,
    not companies; who has signed and ratified, why it is not yet in force, and
    how the EU, Switzerland and the UK implement it.

</div>

### Agentic, thresholds & landscape

<div class="grid cards" markdown>

-   **[CSA Agentic Profile](reference_csa_agentic_profile.md)**

    ---

    Cloud Security Alliance's agentic extension of the NIST AI RMF, plus the
    AI Controls Matrix and catastrophic-risk work.

-   **[Berkeley CLTC](reference_berkeley_cltc.md)**

    ---

    UC Berkeley's intolerable-risk and AI-enabled cyber-threat thresholds —
    the "red lines" layer of AI governance.

-   **[NIST ITL Standards Landscape](reference_nist_itl_landscape.md)**

    ---

    NIST ITL's map of the global AI standards landscape — the meta-source that
    flags new standards worth tracking.

</div>

## How this library stays current

A single scheduled watch routine checks each source on its cadence. When it
detects a substantive change, it opens a **pull request** with the proposed
update, the before/after snapshot hashes, and an auditor note. **Nothing lands
on a page without a human reviewing that diff** — the same provenance
discipline an external auditor must demonstrate to a client. See the
[changelog](changelog.md) for the running history.

<div class="sb-about" markdown>

<p class="sb-about-eyebrow">About the author · professional services — the reference library above stands on its own</p>

## About the author — work with me

<img src="assets/portrait.png" alt="Portrait of Siegfried-Thor Bolz" class="sb-portrait">

This library is built and maintained by **Siegfried-Thor Bolz** — an Enterprise
**Adobe Experience Manager (AEM / AEMaaCS) architect & developer** and **AI risk
auditor** near Munich, Germany, and Managing Director of CQ-Factory GmbH (Adobe
Solution Partner, Silver). The red thread of my work: *from a rock-solid CMS to a
governed, secure, end-to-end AI integration.* I can both **build** AI platforms
and **audit** them against regulation — a rare combination. This watch system is
a live demonstration of that discipline: it's how I keep a regulatory map current
against a fast-moving target, with a defensible, provenance-backed trail.

??? note "How I can help — services, credentials & contact"

    - **AI governance, compliance & risk auditing** — assessing AI systems against
      the EU AI Act, NIST AI RMF, ISO/IEC 42001 & 27001, the OWASP LLM & Agentic
      Top 10 and MITRE ATLAS; risk classification, model cards, AI-SBOM, a living
      risk register and control testing along Three Lines of Defence.
    - **Active monitoring** — standing up watch pipelines like this one so your
      compliance map never silently drifts out of date.
    - **Secure, cloud-ready AEM & AI engineering** — AEM / AEMaaCS architecture,
      migrations and the *AEM Exit* to headless, plus RAG / agentic AI on Google
      Cloud — with web-application security and clean code at the core.

    See my applied guide: **[AI audit for enterprise CMS](ai-audit-for-cms.md)**.

    **Credentials** — University of Oxford, *"Managing Enterprise AI Risks"* (2026)
    · [Verify ↗](https://certificates.conted.ox.ac.uk/5d483a65-dba2-47a2-92b0-8acfe0dcfd3a)
    · Packt, *"Generative AI & Agentic AI for Finance"*, Cohort 2 — **100%** (2026)
    · Adobe Solution Partner — Silver (via CQ-Factory GmbH).

    ![University of Oxford — Managing Enterprise AI Risks certificate](assets/cert-oxford.png){ .sb-cert }
    ![Packt — Generative AI and Agentic AI for Finance certificate, final score 100%](assets/cert-genai-finance.png){ .sb-cert }

    **Let's talk:** [siegfried-bolz.de](https://www.siegfried-bolz.de) · [LinkedIn](https://www.linkedin.com/in/sbolz/) · [info@siegfried-bolz.de](mailto:info@siegfried-bolz.de) · [GitHub](https://github.com/siegfriedbolz/ai-governance-watch)

## Acknowledgement

This project is the operational realisation of **Phase 5 — Active Monitoring**
from **[Ajit Jaokar's](https://www.linkedin.com/in/ajitjaokar/)** concept of an *"Enterprise (collective) Second Brain using
Claude Skills"*: the idea that a plain-Markdown knowledge base becomes an
*executable* second brain when skills **reason over** what you know rather than
merely store it. Ajit (University of Oxford) was my tutor on the *Managing
Enterprise AI Risks* programme, and his framing is the intellectual backbone of
this watch system. Read the original:
[*The Enterprise (collective) Second Brain using Claude Skills*](https://www.linkedin.com/pulse/enterprise-collective-second-brain-using-claude-skills-ajit-jaokar-ykode/)
— Ajit Jaokar, LinkedIn (May 2026).

</div>

!!! note "Scope, licence & disclaimer"
    Each page has an **"In plain language"** explainer written in our own words —
    these are explanations, **not** the official or normative text, and **not
    legal advice**. We track **metadata, structure, and short quoted anchors**,
    never the full text. How much may be reproduced follows each source's
    licence, shown in every page's "Provenance & licence" box (e.g. NIST =
    public domain; EU/UK = reuse with attribution; CSA = CC BY-NC-SA; ISO =
    metadata only). Every page links back to its primary source.
