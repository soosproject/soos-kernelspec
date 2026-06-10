# SOOS KernelSpec

**Sovereign Object OS — Kernel Specification**

The KernelSpec is the normative runtime specification for the Sovereign Object OS. It defines the data structures, state machines, invariants, and behavioural contracts that a conformant SOOS kernel implementation must satisfy.

> *"The Sovereign Object is to agentic AI what the IP packet is to the internet — the universal primitive that makes ecosystem-scale deployment possible."*

---

## Status

| Version | Status | Target |
|---------|--------|--------|
| **v3.0.0** | 🔜 Publishing July 2026 | IETF 126 Vienna |
| v3.1.0 | Planned | Late 2026 — incorporates SA-15 through SA-19 |
| v4.0.0 | Planned | Post-Vienna — Rust implementation milestone |

KernelSpec v3.0.0 will be published here ahead of IETF 126 Vienna (July 18–24, 2026).

---

## What is the KernelSpec?

The KernelSpec specifies the runtime layer that sits beneath the 12 SOOS IETF protocol drafts. Where the IETF drafts define the wire formats, event schemas, and normative protocol behaviour, the KernelSpec defines how a kernel implementation instantiates and enforces those protocols at runtime.

**v3 covers:**

- 16-file spec decomposition across 5 dependency levels
- 14 Rust crate workspace architecture
- Sovereign Object (SO) lifecycle — creation, activation, suspension, termination
- Governance Execution Controller (GEC) — Cedar policy engine abstraction
- Memory interface — 5 types (MEM-A through MEM-E)
- Multi-agent delegation and cluster coordination
- Agent session revocation and recovery (R-1 through R-7)
- Temporal governance — Temporal Envelope, Budget, Proximity Events
- Data architecture — three-class taxonomy (Class K/A/E), graph write authority model

---

## IETF Draft Stack

The KernelSpec implements the following 12 IETF Internet-Drafts. All drafts are live on the IETF Datatracker.

| Draft | Title | Page |
|-------|-------|------|
| HEM-04 | Hierarchical Execution Model | [soosproject.ai/drafts/hem](https://soosproject.ai/drafts/hem) |
| CAP-03 | Capability and Authorization Protocol | [soosproject.ai/drafts/cap](https://soosproject.ai/drafts/cap) |
| IDP-04 | Intent Declaration Protocol | [soosproject.ai/drafts/idp](https://soosproject.ai/drafts/idp) |
| GAR-02 | Governed Audit Record | [soosproject.ai/drafts/gar](https://soosproject.ai/drafts/gar) |
| MAD-02 | Multi-Agent Delegation | [soosproject.ai/drafts/mad](https://soosproject.ai/drafts/mad) |
| KIA-02 | Kernel Identity Assertion | [soosproject.ai/drafts/kia](https://soosproject.ai/drafts/kia) |
| AEP-01 | Agent Execution Profile | [soosproject.ai/drafts/aep](https://soosproject.ai/drafts/aep) |
| PT-02 | Progressive Trust | [soosproject.ai/drafts/pt](https://soosproject.ai/drafts/pt) |
| MJWT-01 | Multi-agent JWT | [soosproject.ai/drafts/mjwt](https://soosproject.ai/drafts/mjwt) |
| CAP-RRS-01 | CAP Regulatory Rule Set | [soosproject.ai/drafts/cap-rrs](https://soosproject.ai/drafts/cap-rrs) |
| FAIP-01 | Federated AI Privacy | [soosproject.ai/drafts/faip](https://soosproject.ai/drafts/faip) |
| SOV-01 | Sovereign Object | [soosproject.ai/drafts/sov](https://soosproject.ai/drafts/sov) |

---

## Repository Structure (v3.0.0)

```
soos-kernelspec/
├── README.md
├── CHANGELOG.md
├── spec/
│   ├── 01-so-lifecycle.md
│   ├── 02-zone-architecture.md
│   ├── 03-memory-interface.md
│   ├── 04-kernel-api.md
│   ├── 05-event-log.md
│   ├── 06-cedar-policy.md
│   ├── 07-hem.md
│   ├── 08-progressive-trust.md
│   ├── 09-party-registry.md
│   ├── 10-kernel-api-extended.md
│   ├── 11-mad.md
│   ├── 12-data-architecture.md
│   ├── 13-temporal-governance.md
│   ├── 14-faip.md
│   ├── 15-gec.md
│   └── 16-invariants.md
└── crates/
    └── (14 Rust crates — publishing with v3.0.0)
```

---

## Design Principles

**No vendor lock-in.** No commercial version. No licensing fee. The KernelSpec is an open specification; any conformant implementation is a valid SOOS kernel.

**Separation of concerns.** The GEC (Governance Execution Controller) abstraction separates IETF normative protocol text from the SOOS reference implementation. Cedar is the policy engine in the reference implementation; the spec does not mandate Cedar for conformance.

**Runtime enforcement.** SOOS governance is not advisory. Policies are evaluated at runtime against every agent action before execution. The kernel is the enforcement boundary.

---

## Links

- **IETF drafts + protocol documentation:** [soosproject.ai](https://soosproject.ai)
- **KernelSpec + SDK (this site):** [soosproject.com](https://soosproject.com)
- **IETF 126 Vienna submission status:** [soosproject.ai/vienna](https://soosproject.ai/vienna)
- **GitHub org:** [github.com/soosproject](https://github.com/soosproject)

---

## License

Apache 2.0 — see [LICENSE](LICENSE)

---

*MyAuberge K.K. / Sovereign Object OS Project*
*KernelSpec v3.0.0 — publishing July 2026*
