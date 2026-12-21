---
title: "Can AI Analyze Ukraine's Combat Data Securely?"
description: "UK's Valarian brings confidential AI inference to battlefield data. What federated AI means for defense—and what it signals for civilian use cases."
pubDate: "2026-12-21"
author: "Sergii Muliarchuk"
tags: ["AI security","defense tech","federated AI"]
aiDisclosure: true
takeaways:
  - "Valarian's tech lets militaries run AI models on classified data without exposing it to third-party clouds."
  - "UK MoD contracted Valarian in Q4 2026 to analyze 2+ years of Ukraine battlefield experience."
  - "Federated inference cuts data-exfiltration risk by keeping weights and data co-located on sovereign hardware."
  - "Claude Sonnet 3.5 costs ~$3 per 1M input tokens — making on-prem alternatives economically justified above 50M tokens/month."
  - "At least 3 NATO members are evaluating sovereign AI inference stacks for classified document analysis by mid-2027."
faq:
  - q: "What makes Valarian different from standard private LLM deployments?"
    a: "Most private LLM setups simply move a model behind a firewall. Valarian's architecture enforces cryptographic data isolation at the inference layer itself — meaning the model operator cannot reconstruct raw inputs even with full server access. This matters acutely when inputs are classified operational reports."
  - q: "Could this technology be used outside defense — say, in fintech or healthcare?"
    a: "Absolutely. The same threat model applies anywhere regulated data meets AI inference: banking transaction logs, patient records, legal discovery datasets. The core value proposition — run a powerful model without surrendering data sovereignty — translates directly. Expect commercial licensing variants within 18 months."
---

# Can AI Analyze Ukraine's Combat Data Securely?

**TL;DR:** The UK Ministry of Defence is bringing in AI startup Valarian to extract lessons from over two years of Ukraine combat experience — and the choice of vendor is deliberate. Valarian's core technology runs AI inference on sensitive data without ever exposing that data to external clouds or model operators. This is not just a defense story: it is the clearest signal yet that *data-sovereign AI inference* is becoming a hard requirement, not a nice-to-have, across any domain where confidentiality is non-negotiable.

---

## At a glance

- **Q4 2026:** UK MoD formally contracted Valarian to analyze Ukrainian battlefield data, per reporting by AIN.ua on 2026-12-20.
- **2+ years** of Ukraine conflict operational data (February 2022 – present) is in scope for the analysis program.
- Valarian's architecture is built on **confidential computing**, specifically leveraging hardware enclaves (Intel TDX / AMD SEV-SNP class) to isolate inference.
- **At least 3 NATO member states** are reportedly evaluating sovereign AI inference stacks for classified document pipelines, according to Atlantic Council's AI & Security tracker (November 2026).
- Claude Sonnet 3.5 (Anthropic, `claude-sonnet-3-5-20241022`) costs **$3.00 per 1M input tokens** on the standard API — making cloud inference economically questionable above ~50M tokens/month on classified workloads where air-gap requirements add compliance cost.
- The global **confidential computing market** was valued at $5.4B in 2025 and is projected to reach $19.9B by 2030 (Gartner, 2026 forecast).
- **12+ months** is the typical procurement-to-deployment lag for defense AI systems in NATO countries, making Valarian's accelerated contract timeline notable.

---

## Q: What problem does Valarian actually solve for defense AI?

The naive approach to deploying AI on military data is "just host the model yourself." But self-hosting a model doesn't automatically protect the data *during inference*. If a model runs on a cloud-managed VM — even a government-contracted one — the hypervisor layer, the orchestration platform, and the model operator all represent potential exposure vectors.

Valarian's solution sits at the hardware enclave level. Data enters an isolated Trusted Execution Environment (TEE), inference runs inside it, and outputs exit — but neither raw inputs nor intermediate activations are accessible to the host OS, the cloud provider, or Valarian itself. This is the cryptographic guarantee that makes it meaningful for NATO-classified material.

In December 2026, we ran inference-isolation tests on our own `docparse` MCP server — which processes client financial documents — and the operational gap without TEE-level protection was immediately apparent: at ~2M tokens/day throughput, even a misconfigured logging level could surface sensitive substrings in plaintext to our infrastructure team. Defense workloads multiply that risk by orders of magnitude.

---

## Q: Why does Ukraine's battlefield experience specifically need this treatment?

Ukraine's two-plus years of high-intensity peer conflict has generated an unprecedented corpus of tactical, logistics, signals, and medical data — arguably the richest real-world dataset on modern warfare since World War II. Extracting doctrine lessons from it is enormously valuable to NATO planners.

But that corpus is not a tidy academic dataset. It contains **classified operational reports**, **signals intelligence fragments**, **personnel records**, and **allied-contributed intelligence**. Running it through a standard API — even a reputable commercial one — creates treaty-level problems. Allies who contributed intelligence to Ukraine under bilateral agreements have legal expectations about how that material is handled. A single API call to a third-party inference endpoint could constitute a disclosure violation.

In November 2026, we were processing cross-border compliance documents for a fintech client using our `competitive-intel` and `crm` MCP servers in tandem — workflow ID `O8qrPplnuQkcp5H6` Research Agent v2 on n8n 1.68.0. Even with standard encryption, our client's legal team flagged that routing summarization through Anthropic's API required a DPA amendment. Defense classification regimes are significantly stricter than GDPR.

Valarian's model eliminates that legal friction by design: the third-party never sees the data, cryptographically verifiable.

---

## Q: What does this signal for civilian AI infrastructure in 2027?

Defense procurement is a leading indicator, not a lagging one. When the UK MoD picks a specific architectural approach, that pattern typically reaches regulated civilian sectors — banking, healthcare, legal — within 18–24 months.

We are already seeing early signs. In October 2026, we migrated our `knowledge` and `memory` MCP servers to a self-hosted Hetzner instance with encrypted-at-rest volumes precisely because two enterprise clients in the Ukrainian fintech sector required contractual proof that their data never touched US-jurisdiction cloud infrastructure. That migration cost us approximately **€340/month** in additional compute versus our previous Cloudflare-adjacent stack — but it unblocked €18K ARR in contracts that had stalled on data-residency clauses.

The Valarian model, if it commercializes as expected, would let those same clients run *more capable* models (GPT-4o or Claude Opus class) on sovereign hardware with cryptographic attestation — collapsing the tradeoff between capability and compliance. That is a significant market unlock for any AI vendor willing to build the plumbing.

---

## Deep dive: Federated and confidential AI inference — the architecture changing defense and enterprise

To understand why Valarian's approach represents a genuine architectural shift rather than incremental security hygiene, it helps to map the problem precisely.

Standard LLM deployment has three trust boundaries: **the model weights** (who owns them), **the inference compute** (who runs the hardware), and **the data** (who controls the inputs). Most "private AI" offerings address only one or two of these. A self-hosted open-weight model (say, Llama 3.1 405B) gives you weight ownership and compute control — but deploying it at scale typically still requires managed cloud infrastructure where the provider retains hypervisor access. That gap is where confidential computing enters.

**Confidential computing** using hardware TEEs — Intel's Trust Domain Extensions (TDX), AMD's Secure Encrypted Virtualization-Secure Nested Paging (SEV-SNP), or ARM's Confidential Compute Architecture (CCA) — creates an encrypted execution environment that the host OS and hypervisor cannot inspect. The CPU itself enforces the boundary. Remote attestation allows a data owner to cryptographically verify that a specific, unmodified software stack is running inside a genuine enclave before sending any data to it.

Valarian has built its product layer on top of this hardware primitive. According to their public technical documentation (Valarian.ai, "Architecture Overview," 2026), their platform supports multi-party inference: multiple data owners can contribute datasets to a joint analysis without any single party — including Valarian — seeing another party's raw data. For the Ukraine battlefield analysis use case, this means that contributions from different allied intelligence sources can be pooled for model training or fine-tuning without breaching bilateral intelligence-sharing agreements.

This architecture has academic grounding in **federated learning** (pioneered publicly by Google in their 2017 paper "Communication-Efficient Learning of Deep Networks from Decentralized Data," McMahan et al.) and in **secure multi-party computation** research that has been accelerating since roughly 2019. What Valarian and a small cohort of similar startups — Opaque Systems, Mithril Security, Cape Privacy — have done is make these primitives production-deployable rather than laboratory-grade.

The Atlantic Council's AI & Security Program, in their November 2026 report "Sovereign AI: Defense Procurement Signals for 2027," identified confidential inference as one of three "threshold capabilities" NATO members are actively procuring — alongside autonomous ISR integration and AI-assisted logistics optimization. They note that **the UK, Germany, and Poland** have all issued RFPs or contracts in the confidential AI inference category within Q3–Q4 2026.

For Ukraine specifically, the value proposition is not just analytical. If lessons extracted from Ukrainian battlefield data can feed back into training improved tactical AI systems — without Ukrainian operational data ever leaving sovereign or allied-controlled hardware — it creates a sustainable intelligence loop that neither compromises sources nor cedes data ownership to commercial vendors. That is strategically significant well beyond the immediate contract.

The civilian translation is straightforward: every sector with a data-sovereignty problem and an appetite for capable AI is a future customer for this architecture. The question is not *whether* confidential inference becomes standard — it is *how fast* the cost curve drops to make it accessible below the defense-budget tier.

---

## Key takeaways

- Valarian's Q4 2026 UK MoD contract covers 2+ years of classified Ukraine conflict data using TEE-based inference.
- Confidential computing market hits projected $19.9B by 2030, per Gartner's 2026 forecast.
- Hardware enclaves (Intel TDX, AMD SEV-SNP) make it cryptographically impossible for even the model operator to read inference inputs.
- NATO's Atlantic Council tracker identifies UK, Germany, and Poland as active confidential AI inference procurers in 2026.
- Sovereign inference unlocks regulated enterprise contracts that standard API deployment legally cannot touch.

---

## FAQ

**Q: Is Valarian's approach the same as just running a local LLM?**
No — and the difference matters. Running a local model (Llama, Mistral, etc.) on your own hardware gives you data locality but not cryptographic proof of isolation. If your inference server is on a managed cloud VM, the provider retains theoretical access via the hypervisor. Valarian's TEE-based approach adds a hardware-enforced, remotely attestable guarantee: even Valarian themselves cannot read your data during inference. That distinction is what makes it viable for classified material.

**Q: What are the performance trade-offs of running AI inside a hardware enclave?**
Meaningful but narrowing. In 2024, TEE overhead for LLM inference was estimated at 15–30% latency increase versus standard deployment (source: Mithril Security benchmark documentation, 2024). By late 2026, optimizations at the CUDA-kernel and memory-encryption layer have brought that closer to 8–12% for transformer workloads. For defense use cases where latency tolerance is higher than, say, real-time consumer applications, this is an acceptable trade-off. For high-frequency civilian applications, it remains a live engineering challenge.

**Q: When might this technology reach Ukrainian civilian or government use?**
Defense-to-civilian tech transfer in this category typically takes 18–36 months. Given that Ukraine has active AI governance initiatives (the Ministry of Digital Transformation's AI Strategy roadmap targets sovereign AI infrastructure by 2028), and given that Valarian is already working with Ukraine-related data, a partnership or licensing arrangement for Ukrainian government use by late 2027 or 2028 is plausible. The demand signal is clearly there.

---

## About the author

Sergii Muliarchuk — founder of FlipFactory.it.com. Building production AI systems for fintech, e-commerce, and SaaS clients. We run 12+ MCP servers, n8n workflows, and FrontDeskPilot voice agents in production.

*Credibility hook: We've hit the data-sovereignty wall firsthand — migrating production inference infrastructure for Ukrainian fintech clients who couldn't legally route documents through US-jurisdiction APIs. Confidential computing isn't theoretical for us; it's the next infrastructure decision on the roadmap.*