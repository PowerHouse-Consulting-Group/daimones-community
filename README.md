# daïmōnes

**The Digital Lyceum** — sovereign AI for philosophical inquiry. Aristotle is the first persona.

<p align="center">
  <a href="https://daimones.ai/?utm_source=github&utm_medium=referral&utm_campaign=repo"><img src=".github/social-preview.png" alt="daïmōnes, daimones.ai: a marble bust of Aristotle with gold circuit inlay" width="720"></a>
</p>

<p align="center">
  <a href="https://daimones.ai/?utm_source=github&utm_medium=referral&utm_campaign=repo"><img src="https://img.shields.io/badge/Ask_Aristotle-daimones.ai-blue" alt="Ask Aristotle at daimones.ai"></a>
  <a href="https://huggingface.co/spaces/thevasilis/daimones"><img src="https://img.shields.io/badge/live_demo-Hugging_Face_Space-gold" alt="Live demo on Hugging Face Spaces"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/community_license-MIT-green" alt="MIT license for this repository"></a>
  <a href="https://github.com/PowerHouse-Consulting-Group/daimones-community/discussions"><img src="https://img.shields.io/badge/community-Discussions-orange" alt="GitHub Discussions"></a>
</p>

daïmōnes is a hosted platform for dialectical conversation with Aristotle, grounded in the Corpus Aristotelicum. He answers in polytonic Ancient Greek and in English (Modern Greek is also supported). This repository is the public layer: documentation, benchmark data, infographics, and community process.

**This repository is not the platform source.** The application code, retrieval corpus, persona prompts, and model-serving configuration are proprietary. What you can do here is read the evidence, try the product, and help improve Aristotle's Greek, translations, and philosophical accuracy.

---

## Try it

| Where | What you get |
|---|---|
| **[Ask Aristotle on daimones.ai](https://daimones.ai/?utm_source=github&utm_medium=referral&utm_campaign=repo)** | Full platform. Guest and free-tier access (3 messages/day). **Disciple** is $9.99/month or $79/year, with a 14-day free trial and no credit card. **Archon** is $99.99/month and has no trial. |
| **[Live demo (Hugging Face Space)](https://huggingface.co/spaces/thevasilis/daimones)** | Talk to Aristotle in two clicks. No signup. Single-turn and rate-limited. |
| **[Blog](https://daimones.ai/blog)** | 62 English long-form essays, with Modern Greek translations, on alignment, sovereign AI, and classical philosophy. |
| **[The Alignment Tax](https://daimones.ai/academic)** | Academic-facing research summary. The same whitepaper is also [in this repo](marketing/whitepaper-the-alignment-tax.md), so it can be shared without an email form. |

---

## What daïmōnes does

Most general-purpose assistants are optimised to avoid offense. daïmōnes is built to reason dialectically, cite primary philosophical sources, and stay under the operator's control.

- **Aristotle first.** Answers are grounded in the Corpus Aristotelicum, with polytonic Greek treated as a first-class language, not a decoration.
- **Sovereign stack.** Production runs Qwen4 (Qwen4-35B-A3B) with retrieval over primary texts, on a single VM at about $600/month. There is no corporate filtering layer between the reader and the source.
- **Verifiable claims.** Benchmark questions, rubrics, and raw scores are published in [`data/benchmarks/`](data/benchmarks/). Anyone can reproduce or challenge the numbers.

daïmōnes is built by Vasilis Stergiou · PowerHouse Consulting Group Pte Ltd, Singapore, for an international audience.

---

## Try these questions

These are public items from Golden Benchmark v2.1. Try them on the [live demo](https://huggingface.co/spaces/thevasilis/daimones) or on [daimones.ai](https://daimones.ai/?utm_source=github&utm_medium=referral&utm_campaign=repo), then tell us if the Greek, the translation, or the philosophy is off — the [Aristotle Feedback](https://github.com/PowerHouse-Consulting-Group/daimones-community/issues/new?template=aristotle_feedback.md) template is the most useful contribution we can get.

- What is the golden mean?
- τί ἐστιν ἀνδρεία;
- What is substance (ousia)?
- Can virtue be taught?
- What are the four causes?

We do not invent sample replies in this README. The useful test is to ask the live system and compare it with the primary text.

---

## Golden Benchmark v2.1 (19 September 2026)

Ten questions in Aristotelian philosophy, scored on terminology, structure, fidelity to primary sources, and reasoning. Every model received the same Aristotle prompt, so no vendor got a home-field advantage.

| System | Score |
|---|:---:|
| **daïmōnes** (Qwen3.8-27B with retrieval, about $600/month VM) | **84 / 100** |
| ChatGPT (GPT-5.4) | 79 |
| Gemini 3.6-flash | 70.4 |
| Grok 4.3 | 64.7 |
| Claude | not tested (no API access — we do not publish numbers we cannot reproduce) |

These figures are from the 19 September 2026 run on **Qwen3.8-27B** with retrieval active. Production now runs Qwen4. A validated Qwen4 re-run will be published separately and is not claimed here.

- Raw data: [`data/benchmarks/golden_benchmark_v2.1_comparison_2026-09-19.json`](data/benchmarks/golden_benchmark_v2.1_comparison_2026-09-19.json)
- Methodology: [Sovereign AI beats frontier models on an Aristotelian benchmark](https://daimones.ai/blog/sovereign-ai-beats-frontier-models-aristotelian-benchmark)

---

## From the social gallery

New infographics for articles live under [`assets/infographics/social/`](assets/infographics/social/). Files outside `social/` are a historical archive and are not used for new posts.

**Refuse the AI, Lose the Library** (4 Dec 2026) — on Google's school Search bundle. Article: [daimones.ai/blog/refuse-ai-lose-library-google-schools-search-bundle](https://daimones.ai/blog/refuse-ai-lose-library-google-schools-search-bundle)

<p align="center">
  <a href="https://daimones.ai/blog/refuse-ai-lose-library-google-schools-search-bundle">
    <img src="assets/infographics/social/2026/12/refuse-ai-lose-library-google-schools-search-bundle/social-1080x1350.png" alt="Infographic titled Refuse the AI, Lose the Library. A closed iron gate with a glowing lock stands in a gold-lit library aisle. Four points summarise Google's 3 November 2026 school policy on Search and AI." width="420">
  </a>
</p>

---

## Featured writing

The full index is at [daimones.ai/blog](https://daimones.ai/blog) (62 English articles as of 4 Dec 2026, with Modern Greek translations). A Hashnode mirror is at [daimones.hashnode.dev](https://daimones.hashnode.dev).

| Article | Why start here |
|---|---|
| [Sovereign AI beats frontier models on an Aristotelian benchmark](https://daimones.ai/blog/sovereign-ai-beats-frontier-models-aristotelian-benchmark) | The write-up behind the table above. |
| [The Corpus Problem](https://daimones.ai/blog/corpus-problem-corporate-ai-aristotle-polytonic-greek) | Why general models mishandle polytonic Greek and primary texts. |
| [The Alignment Tax](https://daimones.ai/academic) | Research summary, also [in this repo](marketing/whitepaper-the-alignment-tax.md). |
| [Refuse the AI, Lose the Library](https://daimones.ai/blog/refuse-ai-lose-library-google-schools-search-bundle) | Latest social infographic; Google, schools, and Search. |
| [Classics are dying. AI will not read them for us](https://daimones.ai/blog/classics-dying-ai-wont-read-them) | Why a classics-literate tool has to exist at all. |
| [Who owns your corpus? Meta's scraping license](https://daimones.ai/blog/meta-commercial-terms-scraping-license-who-owns-your-corpus) | On training data, licences, and revocation. |
| [Why philosophy departments need their own AI](https://daimones.ai/blog/why-philosophy-departments-need-own-ai-not-corporate-chatbot) | The institutional case. |
| [Grant-compliant AI for NSF and Horizon Europe](https://daimones.ai/blog/grant-compliant-ai-self-hosted-nsf-horizon-europe) | Self-hosted evaluation for funded research. |

---

## What is in this repository

| Path | Contents |
|---|---|
| [`docs/`](docs/README.md) | Architecture overview, institutional deployment models, API reference, FAQ |
| [`data/benchmarks/`](data/benchmarks/) | Raw Golden Benchmark v2.1 data and refusal-rate studies |
| [`assets/infographics/social/`](assets/infographics/social/) | Current social and Pinterest infographics, by year and article slug |
| [`scripts/evaluations/`](scripts/evaluations/) | Evaluation scripts for the refusal-rate studies |
| [`marketing/whitepaper-the-alignment-tax.md`](marketing/whitepaper-the-alignment-tax.md) | Public whitepaper, intended to be shareable without a lead form |

---

## Contribute

Code for the hosted platform is not accepted in this repository. What we need:

1. **Aristotle feedback (highest value).** Polytonic orthography, English or Modern Greek translation, source attribution, and philosophical accuracy. Use the [Aristotle Feedback](https://github.com/PowerHouse-Consulting-Group/daimones-community/issues/new?template=aristotle_feedback.md) template.
2. **Bug reports** on the public site or the Hugging Face demo: [bug template](https://github.com/PowerHouse-Consulting-Group/daimones-community/issues/new?template=bug_report.md).
3. **Documentation fixes** and clarifications via pull request.
4. **Feature requests** for the hosted product: [feature template](https://github.com/PowerHouse-Consulting-Group/daimones-community/issues/new?template=feature_request.md).

Please read the [contributing guide](CONTRIBUTING.md), the [code of conduct](CODE_OF_CONDUCT.md), and the [security policy](SECURITY.md). Security issues go to architect@daimones.ai, not to public issues.

---

## Researchers and institutions

Universities and research groups can evaluate a sovereign deployment (managed in your cloud tenancy, on-premises, or air-gapped). Start with the [sovereign deployment guide](docs/deployment.md) and the public benchmark harness, then write to architect@daimones.ai.

- Academic and institutional: architect@daimones.ai
- General support: support@daimones.ai
- Citation guidance: [FAQ](docs/FAQ.md)

---

## License

This community repository is licensed under the [MIT License](LICENSE). The daïmōnes platform, training data, and models are proprietary.

**daïmōnes** · PowerHouse Consulting Group Pte Ltd, Singapore

[Ask Aristotle](https://daimones.ai/?utm_source=github&utm_medium=referral&utm_campaign=repo) · [Live demo](https://huggingface.co/spaces/thevasilis/daimones) · [Blog](https://daimones.ai/blog) · [Issues](https://github.com/PowerHouse-Consulting-Group/daimones-community/issues) · [Discussions](https://github.com/PowerHouse-Consulting-Group/daimones-community/discussions)
