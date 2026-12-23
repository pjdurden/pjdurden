<div align="center">

<a href="https://prajj.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/swiss/masthead-dark.svg">
    <img src="assets/swiss/masthead-light.svg" width="100%" alt="Prajjwal Chittori - Payments Engineer, Agents and Money, Creator">
  </picture>
</a>

<sub>
  <a href="#about">About</a> &nbsp;·&nbsp;
  <a href="#experience">Experience</a> &nbsp;·&nbsp;
  <a href="#research">Research</a> &nbsp;·&nbsp;
  <a href="#opensource">Open Source</a> &nbsp;·&nbsp;
  <a href="#packages">Packages</a> &nbsp;·&nbsp;
  <a href="#companies">Companies</a> &nbsp;·&nbsp;
  <a href="#creator">Creator</a> &nbsp;·&nbsp;
  <a href="#projects">Projects</a> &nbsp;·&nbsp;
  <a href="https://prajj.com/articles/">Writing</a> &nbsp;·&nbsp;
  <a href="https://prajj.com/fintech/">Fintech 50</a>
</sub>

</div>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<table>
<tr>
<td width="31%" valign="top">

| At a Glance | |
|---|---|
| Instagram | 22,000+ followers |
| YouTube | 7,860 subscribers |
| LinkedIn | 5,000+ followers |
| **Package downloads** | [![downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fpjdurden%2Fpjdurden%2Fmain%2Fpackages.json&query=%24.total&style=flat-square&label=downloads&labelColor=44403c&color=16a34a)](#packages) **npm + PyPI** |
| **Total views** | **20,000,000+** |

<sub>One format, run with relentless consistency.</sub>

</td>
<td width="69%" valign="top">

**What's New**

<sub>DEC 2026</sub> &nbsp; Recovery seed words re-masked when the app is backgrounded in [ZEUS #6133](https://github.com/ZeusLN/zeus/pull/6133)

<sub>DEC 2026</sub> &nbsp; Wallet session kept locked after a failed settings read in [ZEUS #6138](https://github.com/ZeusLN/zeus/pull/6138)

<sub>DEC 2026</sub> &nbsp; Facilitator gas shortfall reported as its own settle reason in [x402 #4605](https://github.com/x402-foundation/x402/pull/4605)


<sub>PREPRINT</sub> &nbsp; [Cache-aware request planning for black-box LLM APIs](https://doi.org/10.5281/zenodo.21386594)

<sub>PREPRINT</sub> &nbsp; [Executable correctness under KV-cache compression](https://doi.org/10.5281/zenodo.20805562)

</td>
</tr>
</table>

> *You have power over your mind, not outside events. Realize this, and you will find strength.*
>
> Marcus Aurelius

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="home"></a>

## About

Payments engineer. I built money rails for humans: cross-border payments and stablecoins at Visa, liquid staking at Stader Labs (founding engineer → $500M+ TVL), and now Visa card settlement against on-chain vaults at [ether.fi](https://www.ether.fi/).

I'm interested in how AI agents will hold, spend and settle money. Authorization, disputes, KYC and liability all assume a human clicked "pay". Soon nobody clicks anything. Someone still eats the chargeback. Probably you.

I also fix bugs in the infrastructure everybody else builds on - blockchain (Optimism, revm, alloy, celestia-node, ethrex) and AI inference (vLLM, SGLang, candle, mistral.rs, Mooncake, Ray). On the side I explain philosophy to 22,000+ people in 45-second videos. The agents haven't subscribed yet.

**Who I'd like to hear from**

People building payment rails for AI agents: agent checkout, stablecoin settlement, and who is liable when software spends money. Also inference engines, and anything with a hard correctness invariant in it. Or something like that.

<table>
<tr>
<td width="50%" valign="top">

| Profile | |
|---|---|
| **Location** | George Town, Cayman Islands |
| **Hometown** | Delhi, India |
| **Occupation** | Senior Backend Engineer, ether.fi |
| **Education** | Delhi Technological University, B.Tech CSE |
| **Languages** | Go, Rust, Java, Solidity, Python, TypeScript |
| **Chess** | FIDE-registered, 1600+ |
| **Codeforces** | Expert · ~8,000 problems |

</td>
<td width="50%" valign="top">

| Interests | |
|---|---|
| **General** | Liquid restaking, payment rails, LLM inference engines, KV caches, order books |
| **Music** | The fan curve of a GPU under load |
| **Books** | Philosophy, mostly. Then business biographies. |
| **Heroes** | People who ship the boring layer everyone else builds on |
| **Movies** | Anything with a heist and a spreadsheet |
| **Stack** | Go · Rust · Solidity · Java/Spring · TypeScript · Ethereum/EVM · EigenLayer · Kafka · PostgreSQL · Redis |

</td>
</tr>
</table>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="experience"></a>

## Work Experience &nbsp;<sub>2021 - now</sub>

*Backend engineering across crypto and global payments.*

<details open>
<summary><b>ether.fi - Senior Backend Engineer, Card & Vault Products</b>&nbsp; <sub><code>2026 - Present</code></sub></summary>

Building ether.fi Cash, a non-custodial Visa crypto card on liquid-restaking infrastructure where users spend ETH/USDC while their assets continue earning restaking yield.

- Own real-time settlement bridging Visa rails and on-chain vaults (authorization, capture, reconciliation).
- Handling daily Operations regarding Card processing , Acceptance and Risk.

`$ Go · Solidity · Ethereum · EigenLayer · Kafka · PostgreSQL · Redis`

</details>
<details open>
<summary><b>Visa - Senior Software Engineer, Payments & Crypto Initiative</b>&nbsp; <sub><code>2022 - 2026</code></sub></summary>

Worked across traditional cross-border payments and Visa's stablecoin / crypto initiative - the bridge between card networks and digital assets.

- Led an 8-engineer team on a real-time payments platform (monolith plus eight microservices) sustaining 2,000+ TPS at 99.98% uptime.
- Delivered Treasury as a Service for the APAC hub - 15 currencies, clients in 60+ countries, powering roughly 80% of APAC liquidity flows through Visa Direct A2A.
- Built the Network Validations Framework - configurable payer/beneficiary identity checks across 100+ SWIFT message types.
- Prototyped on-chain payment settlement in Solidity and Solana as part of the crypto/stablecoin track.

`$ Java · Spring Boot · Solidity · Rust · RabbitMQ · Hazelcast · Docker · Kubernetes`

</details>
<details open>
<summary><b>Stader Labs - Software Engineer, Founding Team</b>&nbsp; <sub><code>2021 - 2022</code></sub></summary>

Joined as an intern during the final years of my degree at Delhi College of Engineering and grew into a founding member of a ~7-person team building a multi-chain liquid-staking protocol.

- Built Rust / CosmWasm smart contracts powering liquidity pools that scaled past $500M+ in staked assets across multiple chains.
- Led gas-fee analysis and optimization - benchmarking storage and swap costs on Terra/CosmWasm to keep contract execution economical at scale.
- Built a validator analytics platform monitoring 1M+ nodes (React, MongoDB, Ethereum APIs) and APR dashboards.
- Designed cross-chain architecture and on-chain/off-chain synchronization pipelines.

`$ Rust · CosmWasm · TypeScript · Python · React · MongoDB`

</details>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="research"></a>

## Research &nbsp;<sub>16 preprints</sub>

*Preprints, each with a DOI and public code.*

<details>
<summary><b>Cache-aware request planning for black-box LLM APIs</b>&nbsp; <sub><code>2026 · preprint</code></sub></summary>

**Cache-Aware Client-Side Request Planning for Black-Box LLM APIs.** When you consume an LLM through a paid per-token API you pay for the tokens the server processes, so the only lossless lever a client has is re-ordering requests to hit the provider's prompt cache. Formalizes that design space and ships a **greedy prefix-clustering scheduler** that shapes request order to maximize cache hits - **up to 60% billed-cost reduction** on an agentic workload at zero quality loss, Pareto-dominating prompt compression and semantic caching.

[DOI 10.5281/zenodo.21386594](https://doi.org/10.5281/zenodo.21386594) · [pjdurden/cache-aware-request-planning](https://github.com/pjdurden/cache-aware-request-planning)

</details>
<details>
<summary><b>Executable correctness under KV-cache compression</b>&nbsp; <sub><code>2026 · preprint</code></sub></summary>

**Perplexity Holds, Programs Break: Executable Correctness as a Blind Spot of KV-Cache Compression.** KV-cache compression is benchmarked almost entirely on token-overlap and retrieval metrics that never check whether generated code actually runs or a tool call is schema-valid. Introduces **kv-exec-bench**, an open benchmark measuring code unit-test pass@1 and tool-call JSON-Schema validity under compression, built on NVIDIA's `kvpress` so any press works unmodified.

[DOI 10.5281/zenodo.20805562](https://doi.org/10.5281/zenodo.20805562) · [pjdurden/kv-exec-bench](https://github.com/pjdurden/kv-exec-bench)

</details>
<details>
<summary><b>StragglerPolicy - straggler-aware decentralized training</b>&nbsp; <sub><code>2026 · preprint</code></sub></summary>

**Straggler-Aware Elastic Membership for Decentralized Training.** A zero-GPU discrete-event simulator of DiLoCo-style decentralized ML training plus a straggler-aware membership policy for *slow-but-alive* nodes that existing decentralized-training stacks don't handle. **4.59x faster** than the baseline on a persistent-straggler scenario, validated against a `torch.distributed`/gloo DiLoCo loop.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20574905.svg)](https://doi.org/10.5281/zenodo.20574905) · [pjdurden/churn](https://github.com/pjdurden/churn)

</details>

<!-- unproven-papers:start -->
<details>
<summary><b>Conditional results, checked in Lean (13)</b>&nbsp; <sub><code>updated nightly</code></sub></summary>

Each one proves that a result follows if a named open problem is true. The main implication is checked in Lean 4; the open problem itself is not proved. Produced by an automated AI pipeline, not peer reviewed. [pjdurden/unproven-results](https://github.com/pjdurden/unproven-results)

- A Dense Rational-Distance Set Implies Locally Dense Rational-Distance Sets with Arbitrarily Small p-adic Distances. *Assumes: A dense rational-distance set exists.* [DOI 10.5281/zenodo.25553387](https://doi.org/10.5281/zenodo.25553387) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-11-25/019-from-a-dense-rational-distance-set-to-rational-distance-sets.lean)
- A Topological Form of Palis's Finitude Conjecture Implies That Densely Many Systems Have Finitely Many Terminal Energies. *Assumes: Palis global finitude conjecture.* [DOI 10.5281/zenodo.25552969](https://doi.org/10.5281/zenodo.25552969) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-11-25/100-densely-many-systems-have-one-finite-colouring-that-determin.lean)
- A One-Electron Universe Has at Most Two Asymptotic Particle Legs, and Two Legs Force a Finite History of Fixed Parity. *Assumes: One-electron universe.* [DOI 10.5281/zenodo.25552424](https://doi.org/10.5281/zenodo.25552424) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/physics/daily/2026-11-25/030-a-one-electron-universe-has-at-most-two-asymptotic-particle.lean)
- Odd Coverings Give an 𝔽₂[X] Polynomial Whose Shifts All Have an Odd Cyclotomic Factor. *Assumes: An odd covering system exists.* [DOI 10.5281/zenodo.25513810](https://doi.org/10.5281/zenodo.25513810) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-11-26/025-odd-coverings-give-an-x-polynomial-whose-shifts-all-have-an.lean)
- If the Andrews–Curtis Conjecture Fails, Some Counterexample Admits No Partial Elimination of Generators. *Assumes: Andrews-Curtis conjecture fails.* [DOI 10.5281/zenodo.25542671](https://doi.org/10.5281/zenodo.25542671) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-12-15/034-a-presentation-of-the-trivial-group-in-which-andrews-curtis.lean)
- Fuglede's conjecture in dimensions 1 and 2 implies infinite packings by translates. *Assumes: Fuglede conjecture in dimensions 1 and 2.* [DOI 10.5281/zenodo.25513384](https://doi.org/10.5281/zenodo.25513384) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-11-28/056-spectral-sets-in-the-line-and-the-plane-admit-infinite-packi.lean)
- Dvali's Species Hypothesis Forces Near-Degenerate Mass Twins for 99 Percent of Species. *Assumes: 10^32 particle species weaken gravity.* [DOI 10.5281/zenodo.25471718](https://doi.org/10.5281/zenodo.25471718) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/physics/daily/2026-12-15/071-with-10-32-species-at-least-99-percent-have-a-near-twin-in-m.lean)
- A One-Dimensional Real Closed-Universe Hilbert Space Freezes Every Divisible-Time Evolution of Prepared States. *Assumes: A closed universe has only one quantum state.* [DOI 10.5281/zenodo.25472119](https://doi.org/10.5281/zenodo.25472119) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/physics/daily/2026-12-15/022-no-clock-in-a-closed-universe-every-divisible-time-evolution.lean)
- If Metallic Hydrogen Is a Superconducting Superfluid, a Flux-Tuned Rotating Ring Has an Exact, Universal Rotation Period. *Assumes: Metallic hydrogen is a superconducting superfluid.* [DOI 10.5281/zenodo.25439590](https://doi.org/10.5281/zenodo.25439590) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/physics/daily/2026-12-15/091-in-some-megabar-metallic-liquid-state-a-rotating-hydrogen-ri.lean)
- Short-Distance Dimensional Reduction Implies Finite Massless One-Loop Proper-Time Integrals in a Window of Critical Dimensions and a Spectral-Dimension Sum Rule. *Assumes: Spacetime becomes two-dimensional at short distance.* [DOI 10.5281/zenodo.25439357](https://doi.org/10.5281/zenodo.25439357) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/physics/daily/2026-12-16/016-if-spacetime-is-two-dimensional-at-short-distance-every-mass.lean)
- Under MOND, a Galaxy with the Baryons of N Equal Galaxies Shows About 1/√N of Their Combined Apparent Dark Matter. *Assumes: Gravity changes at low acceleration.* [DOI 10.5281/zenodo.25438888](https://doi.org/10.5281/zenodo.25438888) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/physics/daily/2026-12-16/078-far-out-a-galaxy-with-the-baryons-of-n-equal-galaxies-shows.lean)
- The Degree-57 Moore Graph and Ramsey Numbers of the Four-Cycle Versus Large Stars. *Assumes: The degree-57 Moore graph exists.* [DOI 10.5281/zenodo.25430097](https://doi.org/10.5281/zenodo.25430097) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-12-16/064-the-ramsey-number-r-c4-k-1-3193-equals-3251-and-r-c4-k-1-n-i.lean)
- Frankl's Conjecture Implies a Constant Bound on Average First-Hit Cost in Union-Closed Families. *Assumes: Union-closed sets conjecture.* [DOI 10.5281/zenodo.25428374](https://doi.org/10.5281/zenodo.25428374) · [Lean proof](https://github.com/pjdurden/unproven-results/blob/main/math/daily/2026-11-25/058-in-a-union-closed-family-a-fixed-list-of-questions-finds-an.lean)

</details>

<!-- unproven-papers:end -->
<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="packages"></a>

## Packages &nbsp;<sub>5 published</sub>

[![total downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fpjdurden%2Fpjdurden%2Fmain%2Fpackages.json&query=%24.total&style=flat-square&label=downloads&labelColor=44403c&color=16a34a&label=total%20downloads)](https://prajj.com/#oss) across npm and PyPI, refreshed daily.

Small, single-purpose tools for people building coding agents. Each one ships the same
API twice, JavaScript and Python, from a single repo.

| Package | npm | PyPI | Source |
|---|---|---|---|
| **cmd-risk**<br><sub>Advisory risk classifier for shell commands</sub> | [![npm](https://img.shields.io/npm/dt/cmd-risk?style=flat-square&label=npm&labelColor=44403c&color=cb3837&cacheSeconds=3600)](https://www.npmjs.com/package/cmd-risk) | [![PyPI](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fpjdurden%2Fpjdurden%2Fmain%2Fpackages.json&query=%24.packages%5B%27cmd-risk%27%5D.pypi&style=flat-square&label=PyPI&labelColor=44403c&color=3775a9&cacheSeconds=3600)](https://pypi.org/project/cmd-risk/) | [repo](https://github.com/pjdurden/cmd-risk) |
| **cassette-fn**<br><sub>Record and replay LLM tool calls</sub> | [![npm](https://img.shields.io/npm/dt/cassette-fn?style=flat-square&label=npm&labelColor=44403c&color=cb3837&cacheSeconds=3600)](https://www.npmjs.com/package/cassette-fn) | [![PyPI](https://img.shields.io/pepy/dt/cassette-fn?style=flat-square&label=PyPI&labelColor=44403c&color=3775a9&cacheSeconds=3600)](https://pypi.org/project/cassette-fn/) | [repo](https://github.com/pjdurden/cassette-fn) |
| **apply-edit-block**<br><sub>Apply search/replace edit blocks to files</sub> | [![npm](https://img.shields.io/npm/dt/apply-edit-block?style=flat-square&label=npm&labelColor=44403c&color=cb3837&cacheSeconds=3600)](https://www.npmjs.com/package/apply-edit-block) | [![PyPI](https://img.shields.io/pepy/dt/apply-edit-block?style=flat-square&label=PyPI&labelColor=44403c&color=3775a9&cacheSeconds=3600)](https://pypi.org/project/apply-edit-block/) | [repo](https://github.com/pjdurden/apply-edit-block) |
| **ctx-compact**<br><sub>Compact an agent context window</sub> | [![npm](https://img.shields.io/npm/dt/ctx-compact?style=flat-square&label=npm&labelColor=44403c&color=cb3837&cacheSeconds=3600)](https://www.npmjs.com/package/ctx-compact) | [![PyPI](https://img.shields.io/pepy/dt/ctx-compact?style=flat-square&label=PyPI&labelColor=44403c&color=3775a9&cacheSeconds=3600)](https://pypi.org/project/ctx-compact/) | [repo](https://github.com/pjdurden/ctx-compact) |
| **prompt-cache-fit**<br><sub>Shape prompts to fit a provider prefix cache</sub> | [![npm](https://img.shields.io/npm/dt/prompt-cache-fit?style=flat-square&label=npm&labelColor=44403c&color=cb3837&cacheSeconds=3600)](https://www.npmjs.com/package/prompt-cache-fit) | [![PyPI](https://img.shields.io/pepy/dt/prompt-cache-fit?style=flat-square&label=PyPI&labelColor=44403c&color=3775a9&cacheSeconds=3600)](https://pypi.org/project/prompt-cache-fit/) | [repo](https://github.com/pjdurden/prompt-cache-fit) |

*Download counts are live badges, not numbers I typed in. Totals across both registries
are on [prajj.com](https://prajj.com/#oss).*

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="opensource"></a>

## Open Source &nbsp;<sub>54 merged · 27 projects</sub>

| # | Project | Merged | # | Project | Merged |
|---|---|---|---|---|---|
| 1 | [vLLM](https://github.com/vllm-project/vllm) | 2 | 5 | [Ray](https://github.com/ray-project/ray) | 2 |
| 2 | [Mooncake](https://github.com/kvcache-ai/Mooncake) | 9 | 6 | [Optimism](https://github.com/ethereum-optimism/optimism) | 1 |
| 3 | [candle](https://github.com/huggingface/candle) | 2 | 7 | [revm](https://github.com/bluealloy/revm) | 1 |
| 4 | [SGLang](https://github.com/sgl-project/sglang) | 1 | 8 | [Meilisearch](https://github.com/meilisearch/meilisearch) | 1 |

*Merged work on the infrastructure other people build on. Star counts are live; expand a project for the actual bug.*

<table>
<tr>
<td align="center" width="25%">
<a href="https://github.com/vllm-project/vllm"><img src="https://github.com/vllm-project.png?size=96" width="44" height="44" alt="vLLM"><br><b>vLLM</b></a><br>
<img src="https://img.shields.io/github/stars/vllm-project/vllm?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/meilisearch/meilisearch"><img src="https://github.com/meilisearch.png?size=96" width="44" height="44" alt="Meilisearch"><br><b>Meilisearch</b></a><br>
<img src="https://img.shields.io/github/stars/meilisearch/meilisearch?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/sgl-project/sglang"><img src="https://github.com/sgl-project.png?size=96" width="44" height="44" alt="SGLang"><br><b>SGLang</b></a><br>
<img src="https://img.shields.io/github/stars/sgl-project/sglang?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/huggingface/candle"><img src="https://github.com/huggingface.png?size=96" width="44" height="44" alt="candle"><br><b>candle</b></a><br>
<img src="https://img.shields.io/github/stars/huggingface/candle?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
</tr>
<tr>
<td align="center" width="25%">
<a href="https://github.com/mark3labs/mcp-go"><img src="https://github.com/mark3labs.png?size=96" width="44" height="44" alt="mcp-go"><br><b>mcp-go</b></a><br>
<img src="https://img.shields.io/github/stars/mark3labs/mcp-go?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/EricLBuehler/mistral.rs"><img src="https://github.com/EricLBuehler.png?size=96" width="44" height="44" alt="mistral.rs"><br><b>mistral.rs</b></a><br>
<img src="https://img.shields.io/github/stars/EricLBuehler/mistral.rs?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/ethereum-optimism/optimism"><img src="https://github.com/ethereum-optimism.png?size=96" width="44" height="44" alt="Optimism"><br><b>Optimism</b></a><br>
<img src="https://img.shields.io/github/stars/ethereum-optimism/optimism?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/kvcache-ai/Mooncake"><img src="https://github.com/kvcache-ai.png?size=96" width="44" height="44" alt="Mooncake"><br><b>Mooncake</b></a><br>
<img src="https://img.shields.io/github/stars/kvcache-ai/Mooncake?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>9 merged</sub>
</td>
</tr>
<tr>
<td align="center" width="25%">
<a href="https://github.com/vllm-project/aibrix"><img src="https://github.com/vllm-project.png?size=96" width="44" height="44" alt="AIBrix"><br><b>AIBrix</b></a><br>
<img src="https://img.shields.io/github/stars/vllm-project/aibrix?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/bluealloy/revm"><img src="https://github.com/bluealloy.png?size=96" width="44" height="44" alt="revm"><br><b>revm</b></a><br>
<img src="https://img.shields.io/github/stars/bluealloy/revm?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/envoyproxy/ai-gateway"><img src="https://github.com/envoyproxy.png?size=96" width="44" height="44" alt="Envoy AI Gateway"><br><b>Envoy AI Gateway</b></a><br>
<img src="https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/celestiaorg/celestia-node"><img src="https://github.com/celestiaorg.png?size=96" width="44" height="44" alt="celestia-node"><br><b>celestia-node</b></a><br>
<img src="https://img.shields.io/github/stars/celestiaorg/celestia-node?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
</tr>
<tr>
<td align="center" width="25%">
<a href="https://github.com/alloy-rs/core"><img src="https://github.com/alloy-rs.png?size=96" width="44" height="44" alt="alloy"><br><b>alloy</b></a><br>
<img src="https://img.shields.io/github/stars/alloy-rs/core?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/lambdaclass/ethrex"><img src="https://github.com/lambdaclass.png?size=96" width="44" height="44" alt="ethrex"><br><b>ethrex</b></a><br>
<img src="https://img.shields.io/github/stars/lambdaclass/ethrex?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/guidance-ai/llguidance"><img src="https://github.com/guidance-ai.png?size=96" width="44" height="44" alt="llguidance"><br><b>llguidance</b></a><br>
<img src="https://img.shields.io/github/stars/guidance-ai/llguidance?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/dottxt-ai/outlines-core"><img src="https://github.com/dottxt-ai.png?size=96" width="44" height="44" alt="outlines-core"><br><b>outlines-core</b></a><br>
<img src="https://img.shields.io/github/stars/dottxt-ai/outlines-core?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
</tr>
<tr>
<td align="center" width="25%">
<a href="https://github.com/ray-project/ray"><img src="https://github.com/ray-project.png?size=96" width="44" height="44" alt="Ray"><br><b>Ray</b></a><br>
<img src="https://img.shields.io/github/stars/ray-project/ray?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/restatedev/restate"><img src="https://github.com/restatedev.png?size=96" width="44" height="44" alt="Restate"><br><b>Restate</b></a><br>
<img src="https://img.shields.io/github/stars/restatedev/restate?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/LMCache/LMCache"><img src="https://github.com/LMCache.png?size=96" width="44" height="44" alt="LMCache"><br><b>LMCache</b></a><br>
<img src="https://img.shields.io/github/stars/LMCache/LMCache?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/lance-format/lance"><img src="https://github.com/lance-format.png?size=96" width="44" height="44" alt="Lance"><br><b>Lance</b></a><br>
<img src="https://img.shields.io/github/stars/lance-format/lance?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
</tr>
<tr>
<td align="center" width="25%">
<a href="https://github.com/x402-foundation/x402"><img src="https://github.com/x402-foundation.png?size=96" width="44" height="44" alt="x402"><br><b>x402</b></a><br>
<img src="https://img.shields.io/github/stars/x402-foundation/x402?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>4 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/foundry-rs/foundry"><img src="https://github.com/foundry-rs.png?size=96" width="44" height="44" alt="Foundry"><br><b>Foundry</b></a><br>
<img src="https://img.shields.io/github/stars/foundry-rs/foundry?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/stader-labs/stader-terra-kyv"><img src="https://github.com/stader-labs.png?size=96" width="44" height="44" alt="Stader"><br><b>Stader</b></a><br>
<img src="https://img.shields.io/github/stars/stader-labs/stader-terra-kyv?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>2 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/etherfi-protocol/cash-v3"><img src="https://github.com/etherfi-protocol.png?size=96" width="44" height="44" alt="ether.fi"><br><b>ether.fi</b></a><br>
<img src="https://img.shields.io/github/stars/etherfi-protocol/cash-v3?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
</tr>
<tr>
<td align="center" width="25%">
<a href="https://github.com/ZeusLN/zeus"><img src="https://github.com/ZeusLN.png?size=96" width="44" height="44" alt="ZEUS"><br><b>ZEUS</b></a><br>
<img src="https://img.shields.io/github/stars/ZeusLN/zeus?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>7 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/aljazceru/awesome-nostr"><img src="https://github.com/aljazceru.png?size=96" width="44" height="44" alt="awesome-nostr"><br><b>awesome-nostr</b></a><br>
<img src="https://img.shields.io/github/stars/aljazceru/awesome-nostr?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
<td align="center" width="25%">
<a href="https://github.com/vAPI-Network/vapi-network"><img src="https://github.com/vAPI-Network.png?size=96" width="44" height="44" alt="vAPI"><br><b>vAPI</b></a><br>
<img src="https://img.shields.io/github/stars/vAPI-Network/vapi-network?style=flat-square&label=%E2%98%85&labelColor=44403c&color=78716c&cacheSeconds=21600" alt="stars"><br>
<sub>1 merged</sub>
</td>
</tr>
</table>

<details>
<summary><b>vLLM</b> &nbsp;<code>vllm-project/vllm</code></summary>

The standard high-throughput **LLM inference & serving engine** - build-correctness fix in the precompiled-flag test suite ([#44942](https://github.com/vllm-project/vllm/pull/44942)) and a fix for loading partially quantized GPTQ MoE checkpoints, where bf16 MTP drafter experts crashed on load ([#49539](https://github.com/vllm-project/vllm/pull/49539)).

</details>

<details>
<summary><b>Meilisearch</b> &nbsp;<code>meilisearch/meilisearch</code></summary>

Rust search engine - fixed a ranking-rules ordering bug that silently dropped matching hits ([#6437](https://github.com/meilisearch/meilisearch/pull/6437)).

</details>

<details>
<summary><b>SGLang</b> &nbsp;<code>sgl-project/sglang</code></summary>

High-throughput **LLM/VLM serving engine** - fixed the prefill/decode router's cache-aware routing keying chat requests on the first message only; routing on the full conversation lifted KV-cache hits from **~69% to ~96%** and output throughput from **~678 to ~1078 TPS** ([#27430](https://github.com/sgl-project/sglang/pull/27430)).

</details>

<details>
<summary><b>candle</b> &nbsp;<code>huggingface/candle</code></summary>

Hugging Face's minimalist **Rust ML framework** - Qwen3 produced incorrect output for any batch size > 1: the causal mask allocated a batch-independent buffer but claimed a `(b, 1, tgt, tgt + offset)` shape, so batch row 0 read the correct mask and every row after it read past the buffer; fixed by shaping the mask `(1, 1, ...)` and letting the existing `broadcast_add` apply it across the batch ([#3586](https://github.com/huggingface/candle/pull/3586)). The follow-up swept the same defect out of the eight sibling models that carried it - `qwen3_moe`, the quantized Qwen3 pair, `glm4_new`, `quantized_glm4`, SmolLM3 and its quantized twin, and Z-Image's text encoder - where it was more exposed, since Qwen3's mask path was gated to CPU under `flash-attn` while these build the broken mask on every multi-token forward on every backend; centralized as `utils::build_additive_causal_mask` rather than copied eight more times, deleting 306 lines against 189 added ([#3879](https://github.com/huggingface/candle/pull/3879)).

</details>

<details>
<summary><b>mcp-go</b> &nbsp;<code>mark3labs/mcp-go</code></summary>

The leading Go implementation of the **Model Context Protocol (MCP)** - fixed `getServerMetadata` returning `(nil, nil)` instead of an error, closing a silent-failure path in OAuth discovery ([#904](https://github.com/mark3labs/mcp-go/pull/904)).

</details>

<details>
<summary><b>mistral.rs</b> &nbsp;<code>EricLBuehler/mistral.rs</code></summary>

The Rust **LLM inference & serving engine**: fixed reversed FCFS priority in the `PagedAttentionScheduler` preemption path so the oldest request is preempted last ([#2250](https://github.com/EricLBuehler/mistral.rs/pull/2250)), and validated GGUF special-token ids against the vocab to prevent an out-of-bounds panic on model load ([#2282](https://github.com/EricLBuehler/mistral.rs/pull/2282)).

</details>

<details>
<summary><b>Optimism</b> &nbsp;<code>ethereum-optimism/optimism</code></summary>

The **OP Stack** monorepo powering Ethereum L2s (Base, OP Mainnet) - fixed an `op-wheel` metrics bug that wrote block gas twice and left the base-fee gauge unset ([#21127](https://github.com/ethereum-optimism/optimism/pull/21127)).

</details>

<details>
<summary><b>Mooncake</b> &nbsp;<code>kvcache-ai/Mooncake</code></summary>

The **KV-cache store & transfer engine** behind Kimi, used as a disaggregated KV backend by vLLM and SGLang - `mooncake_master` bound its RPC and HTTP servers to the numeric wildcard `0.0.0.0`, which the acceptors resolved through `getaddrinfo()`, so environments that answer `EAI_NONAME` for numeric literals killed startup with *bad address: 0.0.0.0*; fixed by pinning the dependency to a revision that parses numeric IP literals directly ([#2919](https://github.com/kvcache-ai/Mooncake/pull/2919)), and fixed an SSD-offload duplicate-key storm under concurrency: when two offload flows shared a KV prefix block, the bucket backend's intentional single-writer-per-key `OBJECT_ALREADY_EXISTS` rejection was treated as fatal by `FileStorage::OffloadObjects`, aborting the whole offload and leaving the decode node with `INVALID_KEY` floods; made duplicate-key rejection a recoverable per-bucket condition ([#2967](https://github.com/kvcache-ai/Mooncake/pull/2967)). The third fix stopped an RDMA endpoint rebuild storm: when a QP reported an `mlx5` local completion fault the slice was handed to the other bonded RNIC, which had no endpoint for that peer NIC and so ran a full handshake with fresh QP numbers, then handed it straight back when the fault recurred - two RNICs ping-ponging the same slices at worker-loop speed, with neither brake applying, since the local-failure branch deliberately never marked the rail failed and the context-health counter is cleared by any concurrent healthy completion; the failing local-to-peer rail is now charged an error in the existing rail monitor, so the threshold the remote-failure path already uses pauses that path after five faults and auto-recovers it ([#3387](https://github.com/kvcache-ai/Mooncake/pull/3387)). The fourth stopped a metadata stall: `ClearStaleHandles` walked an entire shard while holding its write lock, and a mass client expiry marks handles stale table-wide, so the sweep blocked every RPC on the shard until it moved on; it now picks matching keys under the read lock and cleans only those in bounded write-lock batches, so the exclusive hold is capped by batch size instead of shard size ([#3593](https://github.com/kvcache-ai/Mooncake/pull/3593)). The fifth fixed an over-reported prefix match in the conductor: `PrefixCacheTable::Query` turned matched blocks into tokens as if every block were full, but the SGLang hash chain deliberately ends in a partial block, so a 40-token prompt with `block_size = 16` came back as a 48-token match, past the end of the prompt; a router trusting that length skipped recomputing KV slots written by a different request, which surfaced as off-topic generation. The match is now clamped to the queried token count, leaving the vLLM full-block chain bit-for-bit unchanged ([#4164](https://github.com/kvcache-ai/Mooncake/pull/4164)). The sixth stopped a host crash: when `RealClient` setup failed, `client_` stayed null, and the eight batch entry points LMCache uses for bulk KV I/O (`batch_get_buffer`, `batch_put_from` and the rest) ran their metrics observer unconditionally, dereferencing the null client and taking down the vLLM process. The observer is now gated on a live client, so callers get the per-key errors the internal path already produced ([#4633](https://github.com/kvcache-ai/Mooncake/pull/4633)). The seventh moved an Ascend HCCS failure to where it belongs: NPU device memory is shared with peers through IPC handles exported on 2 MiB pages, but `AscendDirectTransport` accepted any base address at registration, so a torch_npu allocator sub-block 512 bytes off alignment registered fine and then broke the whole channel at connect time. Remote-accessible device memory that is not 2 MiB-aligned is now rejected at registration with `ERR_INVALID_ARGUMENT` and a log line naming the address and required alignment, before any state is created ([#4903](https://github.com/kvcache-ai/Mooncake/pull/4903)). The eighth kept an HA metric honest across recovery: the `ha_oplog_applied_sequence_id` gauge was only written in `OpLogApplier::ApplyOpLogEntry()`, so when a hot standby installed a recovered baseline (batch OpLog snapshot bootstrap, warm start from local state, a preserved promotion cursor on restart, or a runtime re-bootstrap) and no entries followed, the gauge kept its initial or stale value while `GetSyncStatus().applied_seq_id` reported the real position. `HotStandbyService` now sets the gauge at the four sites where a baseline becomes the live standby state, and deliberately not in `OpLogApplier::Recover()`, which the snapshot provider also calls on temporary candidate appliers while the old state is still serving ([#4402](https://github.com/kvcache-ai/Mooncake/pull/4402)). The ninth stopped a double count in Store-RS eviction: an allocation that a background offload had pinned was counted a second time on a later reconcile pass, so `debug_evict_all` reported `evicted = 3` for two keys; the duplicate `commit_eviction` now skips the second release and reports no progress, while the normal cleanup still runs ([#6389](https://github.com/kvcache-ai/Mooncake/pull/6389)).

</details>

<details>
<summary><b>AIBrix</b> &nbsp;<code>vllm-project/aibrix</code></summary>

The vLLM project's **Kubernetes-native LLM-serving** control plane - fixed the ZMQ KV-event decoder dropping `group_idx`/`medium`/`lora_name` from vLLM's `BlockStored` event, which caused false prefix-cache matches on hybrid-attention models ([#2384](https://github.com/vllm-project/aibrix/pull/2384)), and made the KV-event indexer purge a pod's cached prefixes on `AllBlocksCleared` so evicted blocks are no longer served as stale cache hits ([#2385](https://github.com/vllm-project/aibrix/pull/2385)).

</details>

<details>
<summary><b>revm</b> &nbsp;<code>bluealloy/revm</code></summary>

The Rust **EVM behind Foundry & reth** - removed a const-eval panic path in the stack interpreter ([#3735](https://github.com/bluealloy/revm/pull/3735)).

</details>

<details>
<summary><b>Envoy AI Gateway</b> &nbsp;<code>envoyproxy/ai-gateway</code></summary>

The **Envoy-based gateway for AI/LLM traffic** - the MCP proxy failed `initialize` with a 500 when a backend's `initialize` SSE response opened with a keep-alive / empty `data:` event before the JSON-RPC result (seen on some FastMCP backends); the SSE parser now skips non-response events instead of treating them as a fatal parse error ([#2267](https://github.com/envoyproxy/ai-gateway/pull/2267)), and the Anthropic translator dropped the input/cache token usage reported on `message_delta`, so it was left out of the final usage totals; fixed to merge it in ([#2292](https://github.com/envoyproxy/ai-gateway/pull/2292)).

</details>

<details>
<summary><b>celestia-node</b> &nbsp;<code>celestiaorg/celestia-node</code></summary>

The Go node for the **Celestia** data-availability layer - unified the header `TestSuite` constructors behind functional options ([#5041](https://github.com/celestiaorg/celestia-node/pull/5041)).

</details>

<details>
<summary><b>alloy</b> &nbsp;<code>alloy-rs/core</code></summary>

The Rust **Ethereum-types & `sol!` toolkit** used across Foundry, reth and the wider Rust EVM ecosystem - the `sol!` macro silently dropped `Debug`/`PartialEq`/`Eq`/`Hash` derives on the event/error enums it generates for contracts with overloaded events (e.g. Uniswap V3's two `Swap` events), because synthetic `_N`-suffixed variant names didn't resolve; fixed it to compute derivability from the underlying parameter types ([#1118](https://github.com/alloy-rs/core/pull/1118)).

</details>

<details>
<summary><b>ethrex</b> &nbsp;<code>lambdaclass/ethrex</code></summary>

The Rust **Ethereum L1/L2 execution client** by LambdaClass - replaced a too-broad `datadir non-empty` startup check with an actual-DB probe, so unrelated files (e.g. an EthDocker JWT secret) no longer block a fresh node from booting ([#6786](https://github.com/lambdaclass/ethrex/pull/6786)).

</details>

<details>
<summary><b>llguidance</b> &nbsp;<code>guidance-ai/llguidance</code></summary>

The **constrained-decoding engine** behind structured / JSON-Schema output in vLLM, SGLang and llama.cpp - fixed `multipleOf` rejecting negative multiples ([#357](https://github.com/guidance-ai/llguidance/pull/357)) and made `max_tokens=0` rules compile to the empty string ([#356](https://github.com/guidance-ai/llguidance/pull/356)).

</details>

<details>
<summary><b>outlines-core</b> &nbsp;<code>dottxt-ai/outlines-core</code></summary>

The Rust **JSON-Schema to regex core** behind Outlines' structured generation - the `date` format regex applied a uniform 01-31 day range regardless of month, so constrained decoding could emit impossible dates such as `2022-02-31` and `2022-04-31`; made the day range month-aware, deliberately leaving leap years unvalidated to keep the compiled regex bounded ([#258](https://github.com/dottxt-ai/outlines-core/pull/258)). The `date-time` format had the mirror problem in the other direction: it accepted only a `Z` suffix, so RFC3339 numeric offsets such as `2021-01-01T00:00:00+05:30` were rejected outright; added the `(+|-)HH:MM` offset while keeping it optional so offset-less strings still match ([#257](https://github.com/dottxt-ai/outlines-core/pull/257)).

</details>

<details>
<summary><b>Ray</b> &nbsp;<code>ray-project/ray</code></summary>

The **distributed compute framework** underneath much of the ML training and serving stack - Autoscaler v2 silently lost launch errors whenever a single launch request spanned more than one node type. The reconciler keyed its error lookup on the launch `request_id` alone, but one request carries a whole shape, and both the node-provider and KubeRay paths fan that shape out into one `LaunchNodeError` per node type sharing that id; the sibling errors overwrote each other in the dict and only the last survived, so every other node type never reached `ALLOCATION_FAILED`. Those instances sat in `REQUESTED` until the request timeout fired, holding `max_concurrent_launches` capacity and staying eligible for allocation in later reconcile passes, which let a stale instance claim a Pod launched for a different request. Fixed by keying on the pair that actually identifies a launch error, `(request_id, node_type)` ([#65299](https://github.com/ray-project/ray/pull/65299)). The second fixed a scale-up that never happened: Ray Data's autoscaler copies each live node's resources into the bundles it requests, and it rounded memory to the *nearest* 0.1 GiB, so a node reporting 14.87 GiB became a 14.9 GiB bundle, larger than the node it was copied from. No node of that type could fit it, the autoscaler treated the demand as infeasible, and the cluster never grew; memory now floors to a 1 GiB bucket, making bundle <= node an invariant while still grouping same-type nodes whose reported memory jitters ([#65446](https://github.com/ray-project/ray/pull/65446)).

</details>

<details>
<summary><b>Restate</b> &nbsp;<code>restatedev/restate</code></summary>

The **durable-execution engine** for resilient services and agents - the HTTP ingress forwarded every incoming header to the service, including caller-supplied `x-restate-*` headers, a namespace reserved for metadata the ingress sets itself (such as `x-restate-ingress-path`), so any caller could inject or override it. The ingress now drops incoming `x-restate-*` headers before forwarding, with a regression test that sends spoofed ones and asserts they never reach the service ([#4896](https://github.com/restatedev/restate/pull/4896)).

</details>

<details>
<summary><b>LMCache</b> &nbsp;<code>LMCache/LMCache</code></summary>

The **KV-cache layer** that plugs into vLLM to store and reuse prefix caches across requests and nodes - when an async lookup timed out, `lookup_cache()` returned a miss and dropped the request's `first_lookup_time` entry but left its status pending, so when vLLM asked again for the same id (which it does with nixl + async loading) the pending branch indexed the deleted entry and the `KeyError` took the vLLM worker down. A missing entry is now treated like an expired one, so the request reports a cache miss and vLLM recomputes instead of crashing, with a regression test that drives the timeout then re-query sequence through the public interface ([#3766](https://github.com/LMCache/LMCache/pull/3766)).

</details>

<details>
<summary><b>Lance</b> &nbsp;<code>lance-format/lance</code></summary>

The **open lakehouse format** for multimodal AI data. After a metadata-only column addition, where a new all-null column exists in the schema but not in the existing data files, compaction's binary-copy path must not copy files whose physical column mapping no longer matches the evolved schema. Added regression coverage across Lance file versions V2.0 through V2.3: `ForceBinaryCopy` rejects those source files, while `TryBinaryCopy` falls back to re-encoding, persists the full field and column mapping, and keeps every row and existing column intact with the new column reading as null. Also updated the Python scalar-index compatibility matrix so `15.0.0b2` is the first reader expected to use the row-address index instead of a full scan ([#8479](https://github.com/lance-format/lance/pull/8479)).

</details>

<details>
<summary><b>x402</b> &nbsp;<code>x402-foundation/x402</code></summary>

The open **payments protocol built on HTTP 402** - the Python MCP payment wrappers match an incoming payment against the server's `accepts` list with `find_matching_requirements()` and verify and settle against the matched requirement, but the sync and async helpers that build the settlement-failure receipt, `_create_settlement_failed_result_sync` and `_create_settlement_failed_result_async`, still wrote `config.accepts[0].network` whenever there was no facilitator `SettleResponse` to report: a settlement exception or a metering failure. So a payment that matched the second entry on `eip155:1` and then failed settlement came back in `x402/payment-response` as a failure on `eip155:84532`, and a client reading the receipt saw the wrong chain. Both helpers now take a keyword-only `network` argument and every call site without a settle response passes `payment_requirements.network`, which is what the FastMCP wrapper already did; the first-entry fallback stays for callers that pass nothing, with sync and async regression tests that fail settlement on a non-first entry ([#4261](https://github.com/x402-foundation/x402/pull/4261)).


Also a docs fix: the Slack link in `SECURITY.md` now points at the `slack.x402.org` redirect instead of an invite that had expired ([#4389](https://github.com/x402-foundation/x402/pull/4389)).

And a batch-settlement fix: in the EVM scheme a voucher the server has accepted but not yet submitted reserves nothing on-chain, so once a payer's timed withdrawal finalized the later claim reverted with `ClaimExceedsBalance` and the provider went unpaid. The TypeScript `BatchSettlementChannelManager` could skip exactly those channels through its idle window or a custom selector; channels with a pending withdrawal and unclaimed charges are now always claimed ([#4211](https://github.com/x402-foundation/x402/pull/4211)).

And a settle-reason fix in the TypeScript `@x402/evm` package: when the facilitator's own native balance could not pay for gas, the node's `insufficient funds for gas` rejection was returned as the payer's `invalid_exact_evm_insufficient_balance`. `parseEip3009TransferError` now maps that explicit message to `invalid_exact_evm_facilitator_insufficient_balance`, checked before the payer pattern, and leaves ambiguous messages such as `gas required exceeds allowance (N)` on their previous classification ([#4605](https://github.com/x402-foundation/x402/pull/4605)).

</details>

<details>
<summary><b>Foundry</b> &nbsp;<code>foundry-rs/foundry</code></summary>

Two merged contributions to the **Rust toolkit for Ethereum development** (forge, cast, anvil). `forge lint` silently ran almost no lints when a test or script file was named on the command line, so it exited 0 with no output; it now warns about that path ([#18538](https://github.com/foundry-rs/foundry/pull/18538)). And an anvil regression test asserts that Monad transfer receipts report the gas actually charged, the full gas limit, since Monad pays no refunds ([#18608](https://github.com/foundry-rs/foundry/pull/18608)).

</details>

<details>
<summary><b>Stader</b> &nbsp;<code>stader-labs/stader-terra-kyv</code></summary>

Merged contributions to **Stader's Terra KYV** (know-your-validator) monitoring tool: added a self-delegated amount field to the validator metrics, computed per validator and recorded with the metrics, with tests for the metric functions ([#5](https://github.com/stader-labs/stader-terra-kyv/pull/5)); and fixed issues around the slashing pointer ([#6](https://github.com/stader-labs/stader-terra-kyv/pull/6)).

</details>

<details>
<summary><b>ether.fi</b> &nbsp;<code>etherfi-protocol/cash-v3</code></summary>

Merged contribution to **ether.fi's** `cash-v3`: removed a duplicate Audits section from the README ([#148](https://github.com/etherfi-protocol/cash-v3/pull/148)).

</details>

<details>
<summary><b>ZEUS</b> &nbsp;<code>ZeusLN/zeus</code></summary>

Merged contributions to the **mobile Bitcoin and Lightning wallet**: the LSPS1 and LSPS7 order screens copied the store's `get_order` reply only once, from an untracked 3 s timer that outlived the screen, so a later reply was never shown; a MobX reaction filtered by `order_id` now applies each reply when it arrives and is disposed on unmount ([#5911](https://github.com/ZeusLN/zeus/pull/5911)); and the Nostr Wallet Connect invoice notification no longer shows raw LNURL metadata or zap-request JSON when a `make_invoice` request carries a `description_hash` ([#5971](https://github.com/ZeusLN/zeus/pull/5971)).

And an empty POS custom tip fix: with a custom tip set to an amount and the field left empty, the default 21% tip was computed in sats and then converted as if it had been typed in the selected units, so in fiat 2,100 sats were read as $2,100 and in BTC as 2,100 BTC, on the totals and the printed receipt alike. The default now comes straight from a new `calculateCustomTipSats()` helper in `utils/PosUtils.ts`, which converts only typed amounts, and the placeholder shows the default in the selected units ([#5878](https://github.com/ZeusLN/zeus/pull/5878)).

And two Cashu send-screen fixes: `CashuSendingLightning` had no `gestureEnabled: false`, unlike its sibling sending screens, so the iOS swipe-back gesture returned to the payment request screen, which quoted the same invoice again while the first melt could still settle; the screen now disables the gesture ([#6036](https://github.com/ZeusLN/zeus/pull/6036)). And a melt left in flight, where the mint reports Pending or the quote check times out, was shown as a failure with a Try again button; when the in-flight payment matches the invoice on the screen, it now shows the same pending state as `SendingLightning`, and hardware back goes to Wallet instead of the pay screen ([#5977](https://github.com/ZeusLN/zeus/pull/5977)).

And two lock and seed-screen fixes: when the settings blob could not be read at launch, the in-memory defaults, which carry no PIN, were used to start the session, so a later successful read restored the PIN while `loggedIn` stayed `true`, and choosing a wallet from Menu > Wallets skipped the Lockscreen until the next background lock or restart. `getSettingsAndNavigate` now treats a failed read as settings unknown and starts neither the session, POS nor a wallet until a read succeeds ([#6138](https://github.com/ZeusLN/zeus/pull/6138)). And the recovery seed screen did not re-mask revealed words when the app was backgrounded, so the full seed stayed in the iOS app switcher snapshot; `SeedRecovery` now re-masks them on `inactive` and `background` ([#6133](https://github.com/ZeusLN/zeus/pull/6133)).

</details>

<details>
<summary><b>awesome-nostr</b> &nbsp;<code>aljazceru/awesome-nostr</code></summary>

Merged contribution to the **curated Nostr resource list**: added the PQMail entry to the Tools section. PQMail is encrypted mail that runs entirely on Nostr: each address has an inbox, key records and ciphertext travel as events on public relays, and there is no mail server or account. It ships as a CLI and a server, with post-quantum encryption and signatures ([#836](https://github.com/aljazceru/awesome-nostr/pull/836)).

</details>

<details>
<summary><b>vAPI</b> &nbsp;<code>vAPI-Network/vapi-network</code></summary>

Merged contribution to the **Router CLI**: `vapi router chat --max-tokens 50` exited 0 and printed nothing against a reasoning model, because the model spent its whole output budget on hidden reasoning and the Router returned `finish_reason: "length"` with empty `content`. The response schema never read that field, so the empty answer came with no explanation. Core now returns it as `ChatResult.finishReason`; on `length` the CLI prints whatever text arrived and a stderr notice that the token limit was reached, and `finishReason` is added to the `--json` output and the `router.chat` result. The exit code stays 0 ([#176](https://github.com/vAPI-Network/vapi-network/pull/176)).

</details>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="companies"></a>

## Companies I Founded &nbsp;<sub>2 ventures</sub>

*Things I started from zero and shipped to real customers.*

<details open>
<summary><b>KuruX Enterprises</b>&nbsp; <sub><code>2025</code></sub></summary>

A sustainable-cleaning consumer brand (**NAMELESS** / **WipeZilla**), built solo end to end - manufacturing, compliance, listings. **₹2L revenue in month one**; now run by family. [wipezilla.in](https://wipezilla.in)

</details>
<details open>
<summary><b>Bizpedia</b>&nbsp; <sub><code>2024</code></sub></summary>

A free, open-source wiki for the world of business - structured, contributor-driven reference. [bizpedia.org](https://bizpedia.org)

</details>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="creator"></a>

## Creator &nbsp;<sub>22K+ following · 20M+ views</sub>

*Short-form philosophy and long-form takes - an audience built on one consistent format.*

<details open>
<summary><b>@prajjwalsinghchittori - philosophy, short-form</b>&nbsp; <sub><code>active</code></sub></summary>

An English quote, explained in Hindi. **22,000+ followers and 20,000,000+ views** across Instagram and YouTube - one format, run with relentless consistency. [Instagram](https://www.instagram.com/prajjwalsinghchittori) · [YouTube](https://www.youtube.com/@prajjwalsinghchittori)

</details>
<details>
<summary><b>What I Think About the Top 50 Fintech Companies of All Time</b>&nbsp; <sub><code>series</code></sub></summary>

Vision over financials - 50 companies, what each got right and wrong, and the founders behind them. [prajj.com/fintech](https://prajj.com/fintech/)

</details>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="projects"></a>

## Side Projects &nbsp;<sub>8 builds</sub>

*Smaller things built to learn or to prove a point.*

<details>
<summary><b>kv-canary</b>&nbsp; <sub><code>KV-cache compression</code></sub></summary>

A canary for **silent KV-cache-compression failures** - functional accuracy (code execution / tool-calls) vs perplexity under quantization & token eviction, scored by a Silent Degradation Score. [pjdurden/kv-canary](https://github.com/pjdurden/kv-canary)

</details>
<details>
<summary><b>churn - StragglerPolicy</b>&nbsp; <sub><code>decentralized training</code></sub></summary>

Deterministic discrete-event simulator of elastic-membership decentralized ML training, plus the straggler-aware membership policy behind the preprint above. [pjdurden/churn](https://github.com/pjdurden/churn)

</details>
<details>
<summary><b>friendly-neighbourhood-6502</b>&nbsp; <sub><code>bare-metal systems</code></sub></summary>

**Cycle-accurate 6502 CPU emulator** down to bus/processor pins, addressing modes, and internal functions, with an OpenGL / Pixel Game Engine graphics frontend. [pjdurden/friendly-neighbourhood-6502](https://github.com/pjdurden/friendly-neighbourhood-6502)

</details>
<details>
<summary><b>CoinSwap</b>&nbsp; <sub><code>CosmWasm + Terraswap</code></sub></summary>

DEX swap contract for LUNA/UST/CW20 tokens, with a gas-fee analysis tool for the Terra blockchain. [pjdurden/CoinSwap](https://github.com/pjdurden/CoinSwap-using-Cosmwasm-and-Terraswap)

</details>
<details>
<summary><b>Gas-Fee Benchmark</b>&nbsp; <sub><code>cw-storage-plus / Terraswap</code></sub></summary>

Benchmarking contract measuring gas costs of storage patterns on Terra/CosmWasm. [pjdurden/Gas_analysis](https://github.com/pjdurden/Gas_analysis_cw_storage_plus_terraswap)

</details>
<details>
<summary><b>Solana Payment System</b>&nbsp; <sub><code>Rust on Solana</code></sub></summary>

Rust payment-settlement program deployed on Solana. [pjdurden/Solana-PaymentSystem-Visa](https://github.com/pjdurden/Solana-PaymentSystem-Visa)

</details>
<details>
<summary><b>Stader APR Dashboard</b>&nbsp; <sub><code>React</code></sub></summary>

React dashboard surfacing staking APR and validator analytics. [pjdurden/Stader-Apr-Dashboard-](https://github.com/pjdurden/Stader-Apr-Dashboard-)

</details>
<details>
<summary><b>Veri5</b>&nbsp; <sub><code>payments identity API</code></sub></summary>

Real-time identity and account verification API for cross-border payments. [pjdurden/veri5-mvp](https://github.com/pjdurden/veri5-mvp)

</details>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="skills"></a>

## Technical Skills &nbsp;<sub>stack</sub>

| Stack | |
|---|---|
| **Languages** | Go · Rust · Solidity · TypeScript · Java · Python · C++ |
| **Blockchain** | Ethereum · EigenLayer · CosmWasm · Solana · Foundry |
| **Backend** | Spring Boot · Kafka · PostgreSQL · MongoDB · Redis · Docker · Kubernetes · AWS |
| **AI / ML systems** | vLLM · PyTorch · torch.distributed · DiLoCo · decentralized training |

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="competitive"></a>

## Competitive Programming &nbsp;<sub>Codeforces Expert · FIDE 1600+</sub>

<details>
<summary><b>Ratings, contests and mentoring</b></summary>

Achieved **Codeforces Expert** during university (pre-2022, before AI coding assistants) - a credential earned through unassisted algorithmic problem-solving under contest conditions.

- **Codeforces** - Expert · [pjdurden](https://codeforces.com/profile/pjdurden)
- **CodeChef** - peak rating 1890 · [pjdurden](https://www.codechef.com/users/pjdurden)
- **LeetCode** - peak rating 1679 · [Pjdope](https://leetcode.com/Pjdope/)
- **[Code-A-Thon](https://dare2compete.com/hackathon/1022-code-a-thon-code-a-thon/details)** - Rank 5 (College Rank 1)
- Cleared the Facebook Hacker Cup Qualification Round (2020); Google Kick Start Round B (2021).
- Mentored 300+ students in algorithms and software engineering through [GirlScript](https://www.girlscript.tech/about).

</details>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<a name="writing"></a>

## Writing &nbsp;<sub>106 essays</sub>

*106 essays and counting.*

- [Taking a Liquid-Staking Protocol Past $500M+ TVL](https://prajj.com/articles/) - founding-engineer lessons
- [₹2 Lakh in Month One](https://prajj.com/articles/) - building a physical brand solo
- [From Codeforces Expert to ~8,000 Problems](https://prajj.com/articles/) - a practice system
- [How I Built a 22K Audience With One Format](https://prajj.com/articles/) - consistency over creativity

[All writing →](https://prajj.com/articles/)

<img src="assets/swiss/rule.svg" width="100%" alt="">

<div align="center">

<a name="awards"></a>

## Awards &amp; Affiliations

<div align="center">

<sub>
  Featured by <b>Y Combinator Startup School</b> (KuruX) &nbsp;·&nbsp;
  Guest on The Irusha Podcast, <i>"Blockchain startup ecosystem in India"</i> (2022)
</sub>

<sub>
  <a href="https://codeforces.com/profile/pjdurden">Codeforces Expert</a> &nbsp;·&nbsp;
  FIDE-registered, 1600+ &nbsp;·&nbsp;
  <a href="https://wipezilla.in">KuruX Enterprises</a> &nbsp;·&nbsp;
  <a href="https://bizpedia.org">Bizpedia</a>
</sub>

</div>

<img src="assets/swiss/rule.svg" width="100%" alt="">

<div align="center">

<sub><a href="mailto:prajjwalchittoriwork@gmail.com">prajjwalchittoriwork@gmail.com</a> &nbsp;·&nbsp; <a href="https://prajj.com/">prajj.com</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/prajjwal-chittori/">LinkedIn</a> &nbsp;·&nbsp; <a href="https://x.com/pdurdenj">X</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/prajjwalsinghchittori">Instagram</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@prajjwalsinghchittori">YouTube</a> &nbsp;·&nbsp; <a href="https://prajj.com/fintech/">Top 50 Fintech</a></sub>

<sub>Hand-coded in a text editor. <a href="https://prajj.com/retro.html">The 1999 edition still exists.</a></sub>

</div>
