<h1 align="center">Hey, I am Barba 👋</h1>

<p align="center">Senior Smart Contract & Security Engineer · Cross-chain DeFi · Chainlink Developer Expert</p>

I'm a smart contract and security engineer from Brazil. I build cross-chain DeFi infrastructure, try to break it and prove it with invariants.

| | |
|---|---|
| Current role | Solidity Developer at Wonderland, foundational engineering for frontier Web3 technologies |
| Contribution | 120+ pull requests on the protocol's main codebases |
| Peer review | ~90 pull requests reviewed |
| Tech designs | 15+ as sole or primary author |
| Audit record | 5+ external audits and a public Sherlock contest on code I wrote or reviewed, zero High or Critical findings |
| Invariant fuzzing | Led the protocol-wide program, including cross-chain state |

---

## How I work

These principles shape everything below.

- Design before code. I write the design document first, with its invariants and failure modes.
- Remove before handling. I ask "can we remove this?" before "how do we handle this?", because deleting an unnecessary code removes a whole class of edge cases.
- Tests that can fail. A test only counts if removing its premise breaks it, and expected values never come from the code under test.
- The right layer for each claim. Unit tests guard single calls, integration tests cross real boundaries, and invariants cover state that builds up over many calls.
- No defensive code without a known attack vector, since every line I add is one more line an auditor has to read and wider risk surface.
- AI assists, I decide. Agents review and attack my code, but every finding is checked against the source and nothing ships without my sign-off.

---

## Stack

- Solidity, Foundry, BTT with bulloak, upgradeability (Transparent, UUPS, Diamond), transient storage
- Hyperlane, Chainlink CCIP, CCT, CRE, Functions, Automation, VRF and Data Feeds, xERC20 / ERC-7802
- Safe multisig, role-based access control
- Stateful fuzzing, invariant and mutation testing, Slither, Aderyn
- Go, plus basic Rust, Noir, JavaScript and TypeScript
- Claude Code, multi-agent pipelines, MCP servers

---

## Experience

### Solidity Developer, Wonderland

*Aug 2025 to present · remote*

I build the next-generation, multi-chain protocol of a top-3 DEX by trading volume, owning components from design document to production code.

- Built the cross-chain layer, hub-and-spoke messaging over Hyperlane, and the protocol's xERC20 / ERC-7802 token.
- Built the emissions system, now running on 8+ chains, from rate control and global caps to reward splitting and redemptions.
- Wrote the command modules of a Universal-Router-style router and cut its bytecode by 41% to fit under EIP-170.
- Designed the multi-chain deployment system around deterministic CREATE3 addresses and resumable broadcasts.
- Wrote 15+ technical designs whose format, with invariant lists and failure-mode analyses, became the team's reference.
- Script protocol upgrades and privileged operations as multisig transactions, each prepared for review before signing.
- Designing the monitoring of the protocol's cross-chain configuration updates.

### Blockchain Developer, Concero

*May to Sep 2024 · remote*

I was on the core team of Concero, whose Lanca bridge delivered cross-chain USDC transfers in under 20 seconds, with Chainlink Functions confirming each transfer and liquidity pools fronting the funds while CCIP settled.

- Built the liquidity pools from scratch, a parent pool on Base with child pools on 5 other chains, along with the cross-chain deposit and withdrawal flows between them.
- Worked across the rest of the codebase, from the orchestrator and bridge contracts, upgradeable through Transparent and UUPS proxies, to the JavaScript running inside Chainlink Functions, and integrated a DEX aggregator across Uniswap, Sushi, Aerodrome and Velodrome.
- Brought security practices and testing into the project, and my pool code passed two external audits, by Trail of Bits and Dedaub, with no High or Critical findings.

### Solidity developer and co-author, MyTrevo

*Jun to Aug 2023*

My first Solidity project, started three weeks after I learned the language, became a live cross-chain raffle protocol.

- Built all of its base logic, covering raffle creation with soft caps, ticket sales in multiple stablecoins, refunds and settlement.
- Integrated Chainlink VRF for the draw, and CCIP weeks after its launch so raffles on Polygon could pay prizes on Ethereum.

---

## Security work

I treat security as part of engineering rather than a final review, so it starts at the design document and continues well after the code ships.

- Reviewing designs for broken assumptions, trust boundaries and failure modes before any code exists.
- Building invariant fuzzing campaigns end to end, from property specs to handlers and CI, including cross-chain state.
- Measuring test strength with mutation testing and controlled experiments, not coverage alone.
- Triaging audit findings with a failing proof of concept before any fix.
- Competing in public audit contests, with a Top 5 placement in a Cyfrin CodeHawks contest and a working Foundry proof of concept behind every submission.
- Reporting valid findings through private disclosure to Chainlink BUILD member protocols.

---

## Pipelines and environments I've built

Most of what I build on my own makes security work repeatable.

### Incident response for Web3 protocols

An automated incident-response system for Web3 protocols. Consensus-based monitoring watches declarative invariants after transactions land and trips scoped circuit breakers through a Guardian contract, leaving unpause to humans. It rests on a study of 59 incidents worth $6.57B, where 93% of the losses played out over multiple blocks or hours, long enough for a two-minute breaker to reach about two thirds of the loss. The trade-off is that the first malicious transaction always lands.

### AI-assisted audit pipeline

A multi-agent pipeline for manual smart contract review, running in an isolated environment where untrusted code has no host access. I benchmark it on past audit contests, including Ammplify, the contest Pashov's solidity-auditor publishes its results on. In a single pass it found 10 of 13 Highs, twice what Pashov's v3 found, and with a targeted depth pass it matched their three-pass v4 at 11 of 13 Highs and 23 of 36 findings overall. Across three more contests it found 25 of 33 judged findings. Pashov's numbers come from their own adjudication and mine from my own, so the comparison is close rather than exact.

### Foundry dev environment

A project template that starts every Foundry repo with the guardrails I'd otherwise add by hand. Tests follow the Branching Tree Technique, with bulloak trees driving the unit and integration suites and handler-based invariant tests alongside them. CI runs tests, coverage, linting and Slither on every push, and git hooks enforce formatting and commit conventions before anything leaves the machine. It also ships a Claude Code setup with reviewer and test-writer agents, hooks that block dangerous commands, and skills for the BTT workflow, contract review and pre-deploy checks. The trade-off is weight, since a one-file experiment doesn't need any of this, so it pays off on projects headed for an audit.

### Smaller tools

- A vulnerability-pattern knowledge base in Rust, served over MCP.
- A Claude Code plugin that scaffolds a Foundry invariant suite from a design document, runs it and triages the failures.
- A code review step that runs every change through four read-only agents in parallel, checks every High they report against the source, and leaves every commit, push and post to me.

---

## Teaching and community

I learned by teaching, and I'm a Chainlink Developer Expert.

- A three-level Solidity curriculum in Portuguese, from introduction to advanced Foundry.
- A Chainlink course across five products, with deliberately flawed contracts for students to fix.
- A security workshop on the OWASP Smart Contract Top 10, with exploit-then-fix exercises.
- Lead instructor of the first Ethereum Developer Pack cohort in Brazil, 50 students over 6 months, where a team of 5 won the Modular Carnival hackathon before the course ended.
- Workshops on every Chainlink solution, many on YouTube, plus hackathon judging, translations and technical support for the Chainlink community.

---

## Learning path

Self-taught, no CS degree.

- 2023: Solidity, a first live protocol, Cyfrin Foundry Fundamentals.
- 2024: Cyfrin Advanced Foundry, the Chainlink Bootcamp, Rust basics, smart contract hacking.
- 2025: Advanced smart contract hacking, ZK with Noir, invariant fuzzing with Recon and Chimera, the Chainlink Developer Expert certifications, and the first cohort of the Brazilian Ethereum Core Program (zero-knowledge proofs, cryptography).

### Currently learning

In 2026 I'm learning Chainlink CRE and Go, one of the languages CRE workflows are written in. I'm learning Go in public through seven small Ethereum tools, each one reusing the last and adding a little, and I write every line myself from a step-by-step plan.

- [ethkit](https://github.com/i3arba/ethkit) checks Ethereum addresses for typos and converts between wei, gwei and ether, all offline.
- [ethquery](https://github.com/i3arba/ethquery) is a small version of Foundry's `cast` that asks a node for the latest block, an address's balance and the gas price, using only Go's standard library.
- [ethwatch](https://github.com/i3arba/ethwatch) switches to go-ethereum, the main Go library for Ethereum, and watches new blocks and an address's balance as they change.
- [ethtoken](https://github.com/i3arba/ethtoken), in progress, reads ERC-20 tokens (name, balances and transfers), first by building the contract calls byte by byte and then with code generated by abigen.

---

## Languages

- 🇧🇷 Brazilian Portuguese (native)
- 🇺🇸 English (professional)

---

## Hackathon achievements

I also submitted InvestorHub and NebulaQuest to Chainlink Chromion in 2025.

<p align="center">
  <table align="center">
    <tr>
      <td align="center">
        <img src="./images/horizon.png" alt="Horizon, Chainlink Constellation" width="250"/>
        <br/>
        <b>🏅 Chainlink Constellation 2023</b>
        <br/>
        Top Quality winner
        <br/>
        <a href="https://devpost.com/software/horizon-8qkbv0">View project</a>
      </td>
      <td align="center">
        <img src="./images/trident.png" alt="Trident, Chainlink Block Magic" width="250"/>
        <br/>
        <b>🏅 Chainlink Block Magic 2024</b>
        <br/>
        Top Quality winner
        <br/>
        <a href="https://devpost.com/software/trident-d2lakz">View project</a>
      </td>
      <td align="center">
        <img src="./images/spark.png" alt="Spark, Blockchain Rio Hack" width="250" height="250"/>
        <br/>
        <b>🏆 Blockchain Rio Hack 2024</b>
        <br/>
        1st place
        <br/>
        <a href="https://taikai.network/blockchainrio/hackathons/blockchainriohack24/results">View project</a>
      </td>
    </tr>
  </table>
</p>
