<div align="center">

# SusyLabs

**A research and intellectual property company. We build AI trust infrastructure, a blockchain with post-quantum coin signatures, and new technology from our own lab.**

[susylabs.com](https://susylabs.com/) · [Research](https://susylabs.com/research) · [Infrastructure](https://susylabs.com/infrastructure) · [Roadmap](https://susylabs.com/roadmap) · [Trust](https://susylabs.com/trust) · [Investors](https://susylabs.com/investors)

Gold Coast, Australia

</div>

---

SusyLabs is an Australian research, technology and intellectual property company. Our lab works across quantum computing, post-quantum cryptography, verifiable AI, distributed systems and physics. From that research we engineer and operate a blockchain, evidence and governance products for AI, and applied AI for working businesses. Our infrastructure is model-agnostic: it is meant to serve any AI system, whoever built the model. SusyLabs is not owned by a model provider.

**Mission:** build the infrastructure the AI industry can use, regardless of which company builds the AI.

## What we build

```mermaid
flowchart LR
  R["SusyLabs Research"] --> C["QuantumAI Blockchain<br/>LIVE"]
  R --> T["Attesva<br/>private preview"]
  R --> O["Orchestrator<br/>BUILT, in shadow mode"]
  M["AethersMind<br/>reference AI"] -->|"checkpoints registered"| C
  T -.->|"evidence receipts,<br/>by design, not live"| C
```

| | What it is | Status |
|---|---|---|
| [**QuantumAI Blockchain**](https://github.com/QuantumAI-Blockchain) | A general-purpose Layer 1 blockchain with its own currency and the QVM, an EVM-compatible virtual machine. [qbc.network](https://qbc.network/) | **LIVE**. Governed, and operated by SusyLabs. The QVM is for internal use only today |
| [**Attesva**](https://github.com/Attesva) | An independent platform to see, control and keep records of an organisation's AI. [attesva.com](https://attesva.com/) | **Private preview**. Not a public service yet |
| [**AethersMind**](https://github.com/Aethersmind) | Our research reference implementation: an AI whose model identity and training record are committed on chain. [aethersmind.com](https://aethersmind.com/) | **Research reference implementation** |
| **Orchestrator** | Applied AI agents, engineered around a business and delivered to its own repository. [susylabs.com/orchestrator](https://susylabs.com/orchestrator) | **BUILT**. In shadow mode in our own trade business. No paying client yet |
| **QV wallet** | A desktop custody and governance console for validators and institutions | **BUILT**. Internal test releases only |
| [**Velqorah**](https://github.com/Velqorah) | A future product | In development. No technical information is published |

**LIVE** means running today. **BUILT** means implemented and tested, not yet in public use. **DESIGNED** means specified, in research or development. **PLANNED** means proposed.

## Research and intellectual property

[SusyLabs Research](https://github.com/SusyLabs-Research) is our research arm. We protect what is inventive and publish what others can check.

| Programme | Openness |
|---|---|
| **Q-CORE**: a self-improving research platform for product discovery and evolution, applied first to quantum computer design | Confidential. No quantum hardware built, and no result claimed |
| **Post-quantum cryptography and zero-knowledge proofs** | Papers and code public |
| **Post-quantum signatures for Bitcoin** | In internal review, not published |
| **Mathematical physics** | Early research, not published |
| **Frequency research** | Confidential |

We publish our papers with their limits, and the code that lets anyone check them. All three are preprints and none is peer reviewed yet.

- [Post-Quantum Confidential Transactions with In-Runtime STARK Verification](https://susylabs.com/papers/pq-confidential-stark) · [DOI](https://doi.org/10.5281/zenodo.25493428)
- [Variational Quantum Eigensolver Puzzles as Verifiable Useful-Work](https://susylabs.com/papers/vqe-useful-work-consensus) · [DOI](https://doi.org/10.5281/zenodo.25502678)
- [Statistical Zero-Knowledge for Masked-Trace STARKs: A Proof Roadmap](https://susylabs.com/papers/masked-trace-stark-zk-roadmap) · [DOI](https://doi.org/10.5281/zenodo.25493445)

Three Australian provisional patent applications were filed on 27 November 2026 and are pending. No patent is granted and no trade mark is registered. [Details](https://susylabs.com/ip).

## How we grade evidence

A record, a signature, a hardware attestation and a proof are different things. We label which one a claim rests on, and only L3 and L4 are called verification.

| Level | What it shows | Today |
|---|---|---|
| **L1** Integration record | A request was answered | **PLANNED** |
| **L2** Signed attestation | A named key vouches for the model, input and output | **LIVE** for one reference AI, signed by SusyLabs |
| **L3** Hardware-backed evidence | The workload ran in a measured environment | **PLANNED** |
| **L4** Cryptographic proof | This model produced this output | **PLANNED** |

More: [evidence levels](https://susylabs.com/evidence-levels).

## Roadmap

Six milestones, all **PLANNED**, each with measurable [acceptance criteria](https://susylabs.com/roadmap).

| | Milestone |
|---|---|
| **M1** | External model demonstrator |
| **M2** | Model identity registry, open to any account |
| **M3** | Receipt standard and API |
| **M4** | Independent proof verification |
| **M5** | External training and checkpoint coordination |
| **M6** | Outside validators, multi-party governance and enterprise deployment |

## Principles

1. Infrastructure should be neutral.
2. Evidence has levels.
3. Say what is true today.
4. Security is architectural.
5. Test in real operations.
6. Infrastructure should be inspectable.

Two hard limits: no unattended consensus cutover, and no custody keys generated by an AI agent. [Read the principles](https://susylabs.com/principles).

## Where we are, plainly

- There are no customers or partners yet for the infrastructure, and no partnership with any AI provider exists.
- SusyLabs operates the network today. There is no outside validator operator yet.
- Nothing verifies AI inference today.
- No third-party security audit has been completed.

## Company

| | |
|---|---|
| **Legal entity** | SusyLabs Pty Ltd, Gold Coast, Queensland, Australia |
| **Founder and CEO** | [Ash Brown](https://www.linkedin.com/in/ashbthunder/) |
| **General** | info@susylabs.com |
| **Security reports** | security@susylabs.com ([policy](https://susylabs.com/security)). Please do not open a public issue |
| **Research** | research@susylabs.com |
| **Investors** | [susylabs.com/investors](https://susylabs.com/investors), for sophisticated and professional investors |
| **Follow** | [LinkedIn](https://www.linkedin.com/company/susylabs-ai/) · [X](https://x.com/SusyLabsAi) · [Instagram](https://www.instagram.com/susylabs/) · [Facebook](https://www.facebook.com/susylabs) · [Threads](https://www.threads.com/@susylabs) |

Product source repositories in this organisation are private.

<sub>Nothing here is an offer of securities or tokens. QBC has no market, no guaranteed value and may have little or no value. Not affiliated with SUSY LABS PTE. LTD. (Singapore) or SustLabs. © 2026 SusyLabs Pty Ltd</sub>
