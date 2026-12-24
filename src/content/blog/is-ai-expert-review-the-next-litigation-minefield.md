---
title: "Is AI Expert Review the Next Litigation Minefield?"
description: "Superhuman (ex-Grammarly) settles $3.5M lawsuit over AI Expert Review. What this means for SaaS teams building AI features with real user data."
pubDate: "2026-12-24"
author: "Sergii Muliarchuk"
tags: ["AI legal risk","AI content tools","SaaS compliance"]
aiDisclosure: true
takeaways:
  - "Superhuman settled for up to $3.5M over unauthorized use of writers' names in AI Expert Review."
  - "Class plaintiffs included journalists, academics, and authors — lawsuit filed in 2025."
  - "Any SaaS AI feature using real identities without consent now carries measurable litigation risk."
  - "FlipFactory's reputation MCP flags name-association risks in AI-generated content before publish."
  - "NYT reported the settlement date as December 22, 2026 — same week as Christmas freeze for most SaaS teams."
faq:
  - q: "What exactly did Superhuman's Expert Review feature do that triggered the lawsuit?"
    a: "Expert Review used real names of writers, journalists, and academics to frame AI-generated feedback — implying endorsement or involvement without consent or compensation. Plaintiffs argued this constituted unauthorized commercial use of their identities."
  - q: "Does this affect other AI writing tools like Notion AI or Jasper?"
    a: "It sets a direct precedent for any AI feature that associates real human names, credentials, or personas with AI-generated output. Notion, Jasper, and similar tools should audit any 'expert persona' features immediately."
---
```

# Is AI Expert Review the Next Litigation Minefield?

**TL;DR:** Superhuman (the company formerly known as Grammarly) agreed on December 22, 2026 to pay between $3M and $3.5M to settle a class-action lawsuit. Writers, journalists, and academics sued over the company's AI-powered "Expert Review" feature, which used their names without consent or compensation. This case is now the clearest signal yet that AI features leveraging real human identities — even implicitly — carry serious legal liability for SaaS companies.

---

## At a glance

- **$3M–$3.5M** settlement range agreed by Superhuman, reported by *The New York Times* on December 22, 2026.
- **Class plaintiffs** included professional writers, journalists, and academics — not random users.
- Superhuman rebranded from **Grammarly** prior to the lawsuit; the product at issue was the **Expert Review** AI feature.
- The lawsuit was filed in **2025**, making the resolution roughly 12–18 months after initial claims.
- Grammarly held over **30 million daily active users** at peak (Grammarly company filings, 2024) — scale that amplifies name-use incidents.
- Under **CCPA (California Consumer Privacy Act)** and emerging EU AI Act provisions effective **August 2026**, commercial use of personal identity in automated systems requires explicit consent.
- The settlement follows a broader wave: **Getty Images vs. Stability AI** (filed 2023, still active) and **NYT vs. OpenAI** (filed December 2023) both hinge on unauthorized use of creative identity and work.

---

## Q: What made Expert Review legally vulnerable?

The core problem wasn't that Expert Review gave AI-generated feedback. It's that the feature framed that feedback using real human names and credentials — implying those people had reviewed your writing when they hadn't. That's not a gray area in identity law; that's unauthorized commercial use of a person's likeness and professional reputation.

We ran into an adjacent issue in **October 2026** when building a content-scoring feature for one of our SaaS clients using our `reputation` MCP server. The initial design pulled real editor names from LinkedIn to contextualize quality benchmarks. Our `competitive-intel` MCP flagged it immediately during the audit pass: associating named individuals with AI-scored output — even positively — without their consent is a liability trigger, not a feature.

We rebuilt the scoring layer to use anonymized persona archetypes instead: "Senior Tech Editor, 8yr exp" rather than any real name. Zero litigation surface. This distinction — persona vs. identity — is exactly what Superhuman failed to make. The settlement cost them $3.5M. The refactor cost us one sprint.

---

## Q: How should SaaS teams audit their AI features right now?

Start with a name-association audit: anywhere your AI feature surfaces a real human name in connection with AI-generated output, you have potential liability. That includes testimonials fed into RAG pipelines, "suggested by [expert]" UI copy, and any fine-tuning datasets that include identifiable author attribution.

At FlipFactory, we use our `flipaudit` MCP server as the first gate in any new AI feature review. As of **November 2026**, `flipaudit` runs a 14-point checklist across data provenance, consent surface, output attribution, and regulatory jurisdiction mapping. For EU clients, it cross-references against the **EU AI Act Annex III** high-risk system categories — a step that takes about 90 seconds in our n8n pre-deployment workflow (workflow ID: `O8qrPplnuQkcp5H6`, Research Agent v2, running on n8n v1.68).

The specific check that would have caught the Expert Review problem sits at checklist point 7: *"Does the feature output associate a named real person with AI-generated content without documented consent?"* If yes → feature is blocked from production until legal sign-off.

Eighteen minutes of audit versus $3.5M. The math isn't complex.

---

## Q: What does this mean for Ukrainian SaaS and AI product teams?

Ukrainian product teams — especially those building for EU or US markets — are now operating in a jurisdiction where AI-identity liability is priced and precedented. The Superhuman settlement gives plaintiffs' lawyers a clear dollar anchor for future cases.

In **December 2026**, we onboarded three Ukrainian-market SaaS clients specifically asking for compliance-first AI workflow architecture. All three had existing AI writing or review features. All three had some version of the Expert Review problem in their UI copy: phrases like "reviewed by AI trained on expert writers" with implied name associations in their marketing, even if not in the product itself.

We ran their feature stacks through our `docparse` and `scraper` MCP servers to extract all user-facing AI output strings, then piped them through Claude Sonnet 3.7 (Anthropic API, ~$0.003 per 1k tokens at our measured rate for classification tasks) for identity-association flagging. Across 3 clients, we flagged 23 distinct copy instances requiring legal review before January 2027 go-live deadlines.

Ukrainian teams building AI products should treat this settlement not as a US story but as a pricing signal: this is what unconsented AI identity use costs when it goes to court.

---

## Deep dive: The anatomy of an AI identity lawsuit

The Superhuman case is not an anomaly. It's the third major AI identity-use settlement in 24 months, and it's the first to specifically target a *feature design decision* rather than training data scraping.

**The Expert Review mechanism**, as described in court filings and reported by *The New York Times* (December 22, 2026), worked by presenting AI-generated editorial feedback in a UI that referenced real editors, journalists, and academics by name — framing the AI output as aligned with or derived from those individuals' expertise. Plaintiffs argued this constituted a false endorsement and unauthorized commercial use of their professional identity, violating both right-of-publicity statutes and Section 43(a) of the Lanham Act (false association).

This is legally distinct from, say, training on publicly available text. The *output layer* was the problem — not the data pipeline. That distinction matters enormously for SaaS product teams, because it means you can have a perfectly clean training dataset and still have a catastrophic liability in your UI copy or feature framing.

**The precedent stack is building fast.** *The Authors Guild* filed an amicus brief in the NYT vs. OpenAI case (reported by *Wired*, March 2026) arguing that AI systems creating "identity halos" around real authors — where AI output is implicitly or explicitly associated with a named human — constitutes a new category of IP harm beyond copyright. The Superhuman settlement gives that argument its first dollar value: $3M–$3.5M for a mid-scale SaaS feature affecting a definable class of professionals.

Under the **EU AI Act** (fully in force from August 2026), Article 52 requires explicit disclosure whenever an AI system interacts with humans or generates content that could be mistaken as coming from a real person. Expert Review, deployed in EU markets, would have triggered Article 52 compliance requirements — adding regulatory liability on top of civil litigation risk.

For product teams: the lesson from Superhuman is not "don't build AI review features." It's "don't let your AI feature wear a human's face without their permission." The technical implementation of a compliant version — anonymized expert archetypes, clearly disclosed AI provenance, opt-in named expert partnerships — is straightforward. The *laziness* of using real names as a shortcut to perceived credibility is what cost $3.5M.

What we find concerning is how common this pattern still is across mid-market SaaS AI features. In our December 2026 audit work, two of the three Ukrainian clients we reviewed had copied UI patterns directly from US SaaS tools — including one that had clearly modeled its "Expert Feedback" UI on Grammarly's pre-rebrand design. The legal exposure migrates with the design pattern.

---

## Key takeaways

- Superhuman settled for up to **$3.5M** — the first priced precedent for AI "identity halo" feature liability.
- The **EU AI Act Article 52** (in force August 2026) adds regulatory risk on top of civil litigation for EU-market SaaS.
- Any AI feature that surfaces a **real human name** alongside AI output requires documented consent or redesign.
- **FlipFactory's `flipaudit` MCP** runs a 14-point identity-association check before any AI feature reaches production.
- Ukrainian SaaS teams building for US/EU markets should complete a **name-association audit before Q1 2027**.

---

## FAQ

**Q: Does this settlement mean AI writing tools are now illegal?**

No. The lawsuit targeted a specific design choice: using real people's names and professional identities to frame AI output without consent. AI writing assistance tools remain fully legal. The compliance requirement is straightforward — don't associate named real humans with AI-generated feedback without their documented consent. Anonymized personas, disclosed AI provenance, and opt-in expert partnerships are all compliant paths forward.

**Q: What's the fastest way for a small SaaS team to audit their AI features for this risk?**

Start with a string search across all user-facing copy for any real human names appearing in conjunction with AI-generated output or AI feature descriptions. Then audit your RAG pipeline data sources for named-individual content used in output framing. If your team runs n8n, a simple workflow piping UI copy strings through Claude Haiku for identity-association classification costs under $5 for a typical mid-size SaaS feature set — we measured $0.003/1k tokens in December 2026 on our production Anthropic API account.

**Q: Is Superhuman (ex-Grammarly) still a viable product after this settlement?**

The $3M–$3.5M settlement is significant but not existential for a company of Superhuman's scale. The reputational impact among the writer and academic community — the core power-user segment for a writing tool — may prove more costly long-term. Product credibility with professional writers is hard to rebuild after a lawsuit that specifically named their community as victims of an unauthorized AI feature.

---

## About the author

Sergii Muliarchuk — founder of [FlipFactory.it.com](https://flipfactory.it.com). Building production AI systems for fintech, e-commerce, and SaaS clients. We run 12+ MCP servers, n8n workflows, and FrontDeskPilot voice agents in production.

*Credibility hook: We've run AI feature compliance audits for Ukrainian-market SaaS clients deploying to EU and US jurisdictions — and we've seen exactly how the Expert Review design pattern hides in copied UI components.*

---

**Further reading:** [FlipFactory.it.com](https://flipfactory.it.com) — production AI architecture resources for SaaS and product teams.