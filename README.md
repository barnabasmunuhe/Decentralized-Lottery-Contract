# 🎰 Decentralized Raffle Protocol

A decentralized raffle system built with **Solidity, Foundry, and Chainlink VRF v2.5**, designed to automate participant entry, verifiable winner selection, and prize distribution through on-chain execution.

The project focuses on the engineering principles behind reliable smart contract systems: **verifiable randomness, deterministic state transitions, secure ETH handling, oracle integration, and comprehensive testing.**

---

## Overview

The protocol implements a recurring ETH-based raffle in which participants enter by paying an entrance fee. Once the configured interval has elapsed and the participation conditions are satisfied, the contract requests verifiable randomness from Chainlink VRF to determine the winner.

The selected winner receives the accumulated prize pool, and the raffle transitions into a new round.

### Core Capabilities

- ETH-based participant entry.
- On-chain participant and raffle-state management.
- Chainlink VRF v2.5 integration for verifiable randomness.
- Automation-compatible upkeep functions for condition checking and execution.
- Winner selection based on the fulfilled random word.
- Automatic prize distribution and round reset.
- Foundry-based unit and integration testing.

---

## Architecture

The raffle follows a defined execution lifecycle:

| Stage | Function | Responsibility |
| --- | --- | --- |
| Entry | `enterRaffle()` | Accepts eligible participants and records their entries. |
| Validation | `checkUpkeep()` | Evaluates whether the raffle is eligible for execution. |
| Execution | `performUpkeep()` | Transitions the raffle and requests randomness. |
| Randomness | `fulfillRandomWords()` | Receives verifiable randomness and selects the winner. |
| Settlement | Internal payout logic | Transfers the prize and prepares the next round. |

### External Integrations

- **Chainlink VRF v2.5** — provides verifiable randomness for winner selection.
- **Chainlink Automation-compatible interface** — exposes the conditions and execution logic required for automated upkeep.
- **Foundry** — development, deployment scripting, and automated testing.

---

## Technical Stack

- **Solidity** — smart contract implementation.
- **Foundry** — compilation, testing, scripting, and local development.
- **Chainlink VRF v2.5** — verifiable random number generation.
- **Chainlink Automation** — upkeep-compatible execution architecture.
- **Ethereum / EVM** — execution environment.

---

## Current Development Status

<code>Prototype → Integration Stabilization → Security Hardening</code>

The initial implementation establishes the core raffle lifecycle and its Chainlink VRF integration.

Current engineering work is focused on validating the deployment pipeline, aligning contract and script interfaces, strengthening test coverage, and reviewing the security and failure assumptions around randomness fulfillment and prize settlement.

**This repository is under active development. It is not yet presented as a production-ready protocol.**

---

## Security & Reliability Priorities

The next stage of development is driven by protocol correctness rather than feature count.

| Area | Engineering Objective |
| --- | --- |
| State transitions | Enforce valid transitions between open and calculating states. |
| Randomness lifecycle | Validate request handling and fulfillment assumptions. |
| Prize settlement | Prevent failed payouts from permanently blocking raffle progress. |
| Access control | Define and constrain privileged operations where required. |
| Reentrancy | Review external-call boundaries and settlement ordering. |
| Input validation | Enforce explicit entry and configuration constraints. |
| Fund accounting | Preserve correct prize accounting across raffle rounds. |
| Failure recovery | Define behavior for delayed, failed, or unexpected oracle responses. |

---

## Development Roadmap

### 1. Baseline Stabilization
- Resolve contract, deployment-script, and configuration inconsistencies.
- Establish a reproducible local deployment.
- Validate Chainlink VRF subscription creation, funding, and consumer registration.
- Confirm the complete raffle lifecycle through integration tests.

### 2. Protocol Security
- Review state-transition invariants.
- Harden randomness request and fulfillment handling.
- Evaluate pull-based prize withdrawals and payout failure recovery.
- Establish appropriate access-control and emergency-response mechanisms.
- Review economic and operational assumptions.

### 3. Extended Raffle Functionality
- Multiple-winner selection and configurable prize distribution.
- Round history and settlement records.
- Participation limits and configurable raffle parameters.
- Optional protocol fee and transparent fee accounting.

### 4. Advanced Verification
- Fuzz testing across entry, execution, and settlement paths.
- Invariant testing for state consistency and fund accounting.
- Chain fork testing against supported network configurations.
- Adversarial tests for malicious participants, recipients, and external-call failures.

### 5. Developer & Protocol Experience
- Complete NatSpec documentation.
- Improve event design and frontend-facing read functions.
- Add deployment and operational documentation.
- Evaluate multi-network deployment and additional protocol extensions.

---

## Testing Strategy

Testing is treated as a core part of protocol development, not a final validation step.

| Testing Layer | Objective |
| --- | --- |
| Unit testing | Verify individual functions and expected reverts. |
| Integration testing | Validate interactions between the raffle and Chainlink mocks. |
| Fork testing | Exercise integrations against supported live network environments. |
| Fuzz testing | Explore unexpected inputs and boundary conditions. |
| Invariant testing | Verify protocol-wide state and accounting properties. |

---

## Engineering Principles

Development follows a security-conscious and incremental process:

- Establish correctness before adding functionality.
- Define expected behavior and invariants before implementation.
- Test normal, boundary, and adversarial execution paths.
- Minimize unnecessary trust assumptions and privileged operations.
- Treat external integrations as potential failure boundaries.
- Prefer explicit state transitions and predictable fund accounting.
- Document architectural decisions and operational requirements.

---

## Long-Term Direction

The long-term objective is to evolve the implementation into a modular raffle protocol with clearly defined interfaces for:

- Randomness providers.
- Raffle configurations and game mechanics.
- Prize distribution strategies.
- Governance and protocol administration.
- Multi-chain deployments.
- Frontend applications and protocol analytics.

These are architectural directions, not claims about currently implemented functionality.

---

## Author

**Barnabas Mwangi Munuhe**

Blockchain Engineer | Smart Contracts · DeFi · Web3 Infrastructure

[GitHub](https://github.com/barnabasmunuhe) · [LinkedIn](https://www.linkedin.com/in/barnabasmunuhe03) · [X](https://x.com/BarneyChainDev)

---

*Built with an emphasis on verifiable execution, secure fund handling, and disciplined smart contract engineering.*
