# ECA — Evolutionary Cryptographic Architecture

## Principles, Research Thesis, and Evidence Base

**Version:** 0.1  
**Status:** Research concept / hypothesis — unproven  
**Fields:** Cryptography, security systems, AI-assisted research, formal methods  
**Date:** December 8, 2026

---

## Abstract

**Evolutionary Cryptographic Architecture (ECA)** is a proposed architecture for cryptographic infrastructure in which the operational contract remains stable while the internal cryptographic core, scope of protection, parameters, and security mechanisms can evolve across successive generations.

ECA envisages the use of autonomous or semi-autonomous AI agents to research, design, and attack cryptographic constructions, but does not treat AI as the ultimate authority on security. Every new generation requires independent verification. The system combines cryptographic agility, temporal control, physical sources of entropy, a controlled trust boundary, and data-migration management.

The objective is not to create a single algorithm that remains secure forever. It is to design infrastructure capable of evolving as attackers' capabilities increase, while maintaining continuity of protection and explicit, verifiable security conditions.

**At this stage, ECA is a synthesis of existing ideas and a research hypothesis. It is not a new standard, a ready-to-deploy protocol, or a proven cryptographic paradigm.**

## 1. Definition

ECA is an architecture in which:

1. applications use a stable cryptographic contract independent of any particular algorithm;
2. the cryptographic core can be extended, replaced, and strengthened;
3. newer generations retain controlled support for reading historical data;
4. new writes use the currently approved security profile;
5. data can be migrated to subsequent cryptographic generations;
6. AI assists research and evolution, but its results are subject to independent verification;
7. keys and decryption operations are protected by a controlled trust boundary;
8. physical entropy sources may supply randomness for key generation and other cryptographic operations.

ECA treats cryptography as an evolving infrastructure service, rather than a collection of separate implementations embedded in every application.

## 2. Main Research Thesis

> **Evolutionary Cryptographic Security Hypothesis**
>
> A cryptographic system based on a stable architecture, an evolving cryptographic core, independent verification, physical entropy sources, and temporal data controls may preserve a defined level of security despite increasing adversarial computational and analytical capabilities, provided that every accepted generation satisfies an explicitly defined security model and that transitions between generations preserve the required properties.

The thesis assumes the long-term, potentially unbounded development of AI models and their computational capabilities. It does not assume, however, that a finite algorithm with a finite-length key can remain secure against an adversary with unlimited resources.

The hypothesis concerns the architecture's ability to adapt and preserve security relative to successive, explicitly defined threat models—not the perpetual resistance of a single cipher.

## 3. Five Dimensions of ECA

### I. Mathematics

Mathematics defines cryptographic constructions, their assumptions, and their formal properties.

Scope:
- cryptographic constructions and their parameters;
- number theory, information theory, and computational complexity;
- formal adversary models and security experiments;
- security proofs and reductions;
- formal verification, proof assistants, and independent proof checking;
- analysis of compositions of multiple cryptographic mechanisms.

**Question:** Does a construction satisfy precisely defined security properties under a specified model?

### II. Physics

Physics provides sources of unpredictability that are independent of AI models' predictive capabilities.

Scope:
- thermal and electronic noise;
- physical chaotic processes;
- quantum sources;
- hardware entropy generators;
- min-entropy estimation, conditioning, and source testing.

A physical source of unpredictability does not replace a strong algorithm or correct key management.

**Question:** Where does randomness come from, and what justified bound can be placed on an adversary's knowledge of its value?

### III. Time

Time organizes the evolution of algorithms, keys, and encrypted data.

Scope:
- cryptographic generations (*epochs*);
- temporal asymmetry and directional compatibility;
- key-usage periods;
- rotation, rekeying, and migration;
- ciphertext updates;
- forward secrecy and post-compromise security;
- management of data age and historical copies.

The basic compatibility rule is:

**Read Old — Write New.**

A newer system may read older generations, provided the required keys, decoders, and protections remain available. New writes should use the currently approved profile. An old client must not be able to force a downgrade to a weaker algorithm.

A generation number alone does not prevent rollback. Version metadata must be authenticated, and the policy state and minimum accepted generation must be protected against rollback.

**Question:** How can data remain protected across successive technology generations, including after weaknesses are found in an earlier core?

### IV. Computational Power

Computational power affects both the ability to attack and the defender's research capabilities.

Scope:
- AI research agents;
- automated cryptanalysis;
- generation and analysis of new constructions;
- adversarial testing;
- automation of formal verification;
- parameter scaling relative to the adversary model;
- measurement and explicit reporting of the attacker's computational budget.

An increase in computational power does not automatically improve security. It may improve the ability to find attacks, strengthen analysis, or enable the investigation of more hypotheses. Results require independent assessment.

**Question:** Can defensive, verification, and evolutionary capabilities keep pace with the attacker's capabilities?

### V. Physical Access

Physical access defines part of the trust boundary surrounding keys, hardware, and cryptographic operations.

Scope:
- Cryptographic Gateway;
- HSMs and TPMs;
- hardware-backed key storage;
- secure boot and attestation;
- access control for decryption operations;
- resistance to hardware tampering;
- protection against key leakage and side-channel attacks.

Physical protection does not eliminate network attacks, software attacks, configuration errors, or side channels. It must not be treated as the only security boundary.

**Question:** Who can access keys or decryption operations, under what conditions, and through which interfaces?

## 4. Cross-Cutting Layer: Independent Assurance

Independent verification spans all five dimensions. It is not another source of security, but a mechanism for evaluating claims and changes.

Principles:

- AI does not approve its own code, proof, or design.
- Results should be reproducible and accompanied by evidence artifacts.
- Formal proofs are checked by independent, preferably small and trusted, verification mechanisms.
- A proof checker's correctness does not establish that the specification is correct.
- Tests and failure to find an attack are not proofs of security.
- Every claim must state its adversary model, assumptions, scope, and limitations.
- Statuses should be distinguished: hypothesis, reproduced, machine-verified, and independently validated.

The key principle is **Untrusted Prover, Trusted Checker**: a model may generate proofs without being trusted, provided an independent mechanism can check proof validity. The specification, assumptions, and checker itself must still be trusted.

## 5. Architectural Principles

| Principle | Meaning |
|---|---|
| Invariant Interface | A stable operational contract independent of a particular algorithm |
| Evolutionary Core | A replaceable and extensible cryptographic core |
| Monotonic Security Policy | No automatic downgrade of the required security level |
| Temporal Asymmetry | A newer generation may support historical data; an older generation need not understand the future |
| Ciphertext First | Data remains encrypted by default in storage and in transit |
| Gateway-Mediated Access | Cryptographic operations pass through a controlled domain |
| Physical Entropy | Entropy comes from validated sources, including physical ones |
| Independent Assurance | Every generation requires independent validation |
| Cryptographic Agility | Algorithms, parameters, and providers can be replaced |
| Continuous Data Migration | Data can be migrated as the core evolves |

### Stable Interface and Evolving Core

Applications use abstractions such as `encrypt`, `decrypt`, `sign`, `verify`, `deriveKey`, and `migrate`. They should not be tightly coupled to a particular algorithm family.

The core may change algorithms, parameters, combiners, and protection mechanisms, but every change must preserve the interface semantics or be introduced as a controlled, versioned contract change.

### Cryptographic Gateway

The gateway centralizes:
- identity and authorization controls;
- selection of an approved cryptographic profile;
- key management and rotation;
- encryption and decryption;
- support for historical generations;
- data migration and re-encryption;
- verification of versions, policies, and update evidence.

Storage should not receive keys or uncontrolled access to plaintext. The gateway is, however, a critical trust boundary and requires isolation, redundancy, access controls, and resilience against compromise.

### Data Evolution

When changing an entire algorithm family, migration may require decrypting and re-encrypting data. Some constructions allow ciphertext transformation without revealing plaintext, but this is not a universal property of all schemes.

Migration must account for:
- data integrity before and after migration;
- backups, replicas, exports, and archives;
- historical ciphertext copies obtained by an adversary;
- retirement periods for old cores and keys;
- downgrade and rollback risks.

## 6. Proposed Formalization of the Hypothesis

Let:

- `E_n` denote cryptographic generation `n`;
- `C_n` denote the approved core in generation `n`;
- `Q_n` denote the adversary's computational budget;
- `A_n` denote the set of available attack strategies;
- `Adv_ECA(n)` denote the adversary's advantage in a precisely defined security experiment;
- `ε` denote the permitted upper bound on this advantage.

Working hypothesis:

\[
\forall n:\quad
\operatorname{Approved}(C_n, A_n, Q_n)
\land
\operatorname{SecureTransition}(E_{n-1},E_n)
\Rightarrow
\operatorname{Adv}_{ECA}(n)\leq\varepsilon.
\]

Interpretation: each accepted generation may preserve a specified security level if its core has been verified against the current adversary model and the transition between generations preserves the required properties.

**This formula is not a proof or a complete theorem.** The predicates `Approved`, `SecureTransition`, and the experiment `Adv` require precise definitions. It must also be specified whether security concerns confidentiality, integrity, authenticity, compromise resistance, or an explicitly defined composition of these properties.

### Conditional Security-Preservation Principle

A weaker, conditional theorem can be stated for a specific model:

If every approved generation satisfies an adversarial-advantage bound `ε_crypto`, and deviations arising from entropy, implementation, migration, and verification are bounded respectively by `ε_entropy`, `ε_impl`, `ε_migration`, and `ε_verification`, then—subject to correctly defined experiments and the assumptions of an appropriate hybrid argument—one may obtain a bound of the form:

\[
\operatorname{Adv}_{system}
\leq
\varepsilon_{crypto}
+\varepsilon_{entropy}
+\varepsilon_{impl}
+\varepsilon_{migration}
+\varepsilon_{verification}.
\]

This is a general compositional-argument pattern, not a proof of ECA security. For a concrete system, the dependencies between experiments, protocol composition, key reuse, leakage, gateway behavior, and specification assumptions must be analyzed.

## 7. Limitations and Open Problems

| Problem | Significance |
|---|---|
| Unbounded adversary | No finite key provides general resistance to unbounded brute force |
| Unknown structural attacks | Increasing key length does not fix every class of vulnerability |
| Evolution rate | AI is not guaranteed to find a better core |
| Verification problem | A mathematically correct proof does not guarantee a correct specification |
| Historical ciphertext | Later migration does not protect copies stolen earlier |
| Gateway | Centralization creates a critical trust boundary and a single-point-of-failure risk |
| Physical access | Hardware protection does not eliminate network, software, or side-channel attacks |
| Compatibility | Support for old formats can leave downgrade paths |
| Migration | Not every construction can be updated without exposing plaintext |
| Availability | A fail-closed policy may halt operations if no approved core is available |

ECA cannot guarantee that a more secure generation will always be available. It can, however, require that the system not treat an unverified generation as secure and not automatically weaken its policy merely to continue operating.

## 8. Research Basis and Existing Solutions

ECA combines areas that are already being researched or deployed. The following sources support individual foundations, but none proves the entire ECA architecture.

### Cryptographic Agility

- [NIST CSWP 39-upd1 — Considerations for Achieving Crypto Agility: Strategies and Practices (2026)](https://doi.org/10.6028/NIST.CSWP.39-upd1) — algorithm replacement and adaptation across protocols, applications, software, hardware, firmware, and infrastructure while preserving security and continuity.
- [IETF RFC 7696 — Guidelines for Cryptographic Algorithm Agility](https://www.rfc-editor.org/rfc/rfc7696) — guidance for designing protocols that support algorithm changes.
- [MAgiCS 2026 Proceedings](https://doi.org/10.1007/978-3-032-28946-9) — work on cryptographic migration and agility, including *Cryptographic Agility for Applications: An Assessment Framework and Principled API Design*.

### Entropy and Physical Randomness

- [NIST SP 800-90B — Recommendation for the Entropy Sources Used for Random Bit Generation](https://csrc.nist.gov/pubs/sp/800/90/b/final) — requirements for entropy sources and their validation.
- [NIST SP 800-90C — Recommendation for Random Bit Generator (RBG) Constructions](https://csrc.nist.gov/pubs/sp/800/90/c/final) — constructions combining entropy sources and DRBGs.
- [NIST SP 800-90A — Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final) — deterministic random bit generators.

### Cryptographic Gateway and Key Lifecycle

- [HashiCorp Vault — Transit Secrets Engine](https://developer.hashicorp.com/vault/docs/secrets/transit) — an example of cryptography as a service, key versioning, rotation, and ciphertext rewrapping.
- [Google Tink](https://developers.google.com/tink) — a cryptographic library with abstractions and keysets supporting controlled rotation and the use of older keys.

### AI-Assisted Migration and Research

- [Can AI Migrate Us to the Post-Quantum Era? — arXiv:2612.11211](https://arxiv.org/abs/2612.11211v1) — a survey of AI's role in cryptographic asset discovery, post-quantum migration, and security assurance. The paper concerns migration, not autonomous cipher design.
- [MAgiCS 2026 Proceedings](https://doi.org/10.1007/978-3-032-28946-9) — context for current work on migration, architecture, and cryptographic agility.

### Bibliographic Notes

This list is a starting point, not a complete systematic literature review. Before academic publication, verify the versions, dates, authors, review status, and precise scope of each source, and extend the review to updatable encryption, proxy re-encryption, robust combiners, secure enclaves, HSMs, formal verification, and AI-assisted cryptanalysis.

## 9. Research Program

| Stage | Problem | Expected result |
|---|---|---|
| R1 | Formal Architecture | ECA definitions, components, contract, and trust boundaries |
| R2 | Temporal Security | Formal models of generations, data aging, and migration |
| R3 | Composable Cryptography | Safe conditions for combining and extending cryptographic cores |
| R4 | Physical Entropy & Trust | Model of entropy sources and hardware trust boundaries |
| R5 | Autonomous Research | AI Designer, Attacker, and independent-verifier roles |
| R6 | Security Preservation | Proof, bound, or counterexample for security monotonicity |
| R7 | Prototype & Evaluation | Gateway prototype, data format, migration, and adversarial tests |

Recommended order: R1–R3 first. An autonomous research engine should be implemented only after the system's required properties have been formally specified.

## 10. Key Research Questions

1. Can a stable cryptographic contract be defined independently of an algorithm family?
2. What conditions are sufficient to extend or replace a core without degrading the security properties of the whole system?
3. When can ciphertext be updated without revealing plaintext, including migration between different algorithm families?
4. How can temporal compatibility be formalized while preventing downgrade and rollback?
5. Can AI autonomously generate constructions and proofs that remain independently verifiable?
6. How should the adversary's growing capabilities be modeled, including new attack algorithms rather than only a larger brute-force budget?
7. How can historical data be protected against *Harvest Now, Decrypt Later* scenarios?
8. How can trust in the gateway be minimized and resilience against its compromise be ensured?
9. How should mathematical guarantees, physical entropy, hardware protection, and implementation security be separated?
10. Is there a meaningful definition of monotonic security evolution for an entire infrastructure rather than a single algorithm?

## 11. Conclusion

ECA does not assume that one cipher will remain secure forever. It assumes that cryptography should be designed as infrastructure capable of controlled evolution.

Its five dimensions are:

1. **Mathematics** — formal foundations of security.
2. **Physics** — physical sources of unpredictability.
3. **Time** — evolution of generations and data.
4. **Computational Power** — capacity for attack, analysis, and adaptation.
5. **Physical Access** — protection of hardware, keys, and the trust boundary.

All five are governed by **Independent Assurance**.

The central research question is:

> Can we build a cryptographic system that evolves alongside attackers' capabilities, preserves continuity of data protection, and does not require trusting AI as the ultimate authority on security?

At present, the answer remains a hypothesis. Existing standards and research support the feasibility of many individual components, but do not prove that their integration will provide all the proposed properties.

**Proposed project status: Research Hypothesis — ECA Principles and System Model 0.1.**
