# openQSE QRI Workstream Meeting Summary

- **Meeting:** QRI Paper Working Session
- **Date:** December 2, 2026
- **Primary Topic:** Defining the scope, requirements, and narrative for the Quantum Resource Interface (QRI) paper and associated specification work.

---

# Executive Summary

The meeting focused primarily on the first of Doug's proposed themes for the QRI specification: discoverability of provider capabilities and portability across quantum vendors. Participants discussed lessons learned from LibFabric and debated how QRI should balance a common portable interface with vendor-specific differentiation.

A central outcome was recognition that the paper still needs to more clearly define what QRI encompasses, who its consumers are, and how requirements should be organized. The discussion gradually converged on a software-layer-centric view rather than a persona-centric view.

The team generally agreed that the paper should build from existing QRMI and QDMI concepts, identify common capabilities and gaps, define a portable baseline interface, and document unresolved questions as future work rather than attempting to solve all challenges in the initial specification.

---

# Attendees

- Yoonho Park
- Aleksander Wennersteen
- Doug Oucharek
- Amir Shehata
- Claudio Carvalho
- Samuel Richard
- Matthias Traube
- Qing Ye
- Abdur Rahman Hatim

---

# Major Highlights

## 1. Capability Discovery Is a Key Requirement

Doug emphasized that quantum providers will continue to expose vendor-specific capabilities that cannot be fully standardized. QRI should therefore support capability discovery mechanisms allowing software and users to determine supported features programmatically rather than relying on provider-specific documentation. The group compared this model to lessons learned from LibFabric in HPC networking.

Examples discussed included:

- Reservation semantics
- Scheduling models
- Telemetry and monitoring capabilities
- Error-correction-related functionality
- Vendor-specific hardware services and controls

## 2. Portable Core Plus Extensions

A recurring theme throughout the meeting was that QRI should likely establish:

- A mandatory portable baseline capability set
- Optional provider-specific capabilities
- A process through which commonly adopted optional features can eventually become part of the standardized baseline

Participants viewed this approach as the best compromise between portability and innovation.

## 3. Reservation Semantics Reveal Interoperability Challenges

The discussion highlighted that seemingly simple operations such as "reservation" have significantly different meanings across providers and deployment environments.

Examples included:

- Exclusive allocations
- Shared resource lanes
- Soft reservations
- Policy-driven scheduling reservations

This reinforced the need for richer capability descriptions and discovery interfaces.

## 4. Shift from Personas to Software Layers

One of the most productive discussions centered on how requirements should be organized.

Rather than focusing primarily on human personas such as:

- Application developers
- Compiler developers
- Scheduler developers
- Administrators
- HPC operators

Aleksander Wennersteen suggested organizing requirements around software stack layers and interface consumers such as:

- Scheduling systems
- Resource managers
- Compilation frameworks
- Runtime systems
- Monitoring and telemetry services

Participants generally agreed this framework may provide a cleaner way to define QRI requirements and interfaces.

## 5. Scope Definition Remains a Critical Paper Objective

Several participants observed that the current paper draft still lacks a precise statement of:

- What belongs within QRI
- What is intentionally outside QRI scope
- Whether federated multi-site access should be included
- How cloud and on-premises deployments fit into the architecture
- How future fault-tolerant systems impact the design

Participants agreed that clarifying scope is one of the most important contributions the paper can provide.

## 6. Cloud Versus On-Premises Resource Management

The group discussed differences between cloud providers and on-premises quantum deployments.

Aleksander Wennersteen cautioned against designing QRI around assumptions that only fit one deployment model. Participants agreed that the specification should accommodate both cloud-based and locally managed quantum infrastructures while preserving portability.

## 7. Future Fault-Tolerant Systems Raise New Requirements

Ye, Qing highlighted the likelihood that fault-tolerant quantum computers will require substantial supporting classical infrastructure.

Open questions included:

- Whether QRI should expose classical support resources
- How orchestration systems should manage error-correction infrastructure
- Whether future security and policy requirements should influence interface design

The group agreed these topics are important but likely belong in future-work discussions for the initial paper

---

# Key Conclusions

1. Capability discovery should be treated as a first-class QRI requirement
2. A portable baseline interface remains the primary objective of QRI
3. The combined QRMI/QDMI capability model is a reasonable starting point for defining QRI capabilities
4. The paper should distinguish standardized common capabilities from provider-specific extensions and open gaps
5. Organizing requirements around software layers may be more productive than organizing around user personas
6. The paper should document unresolved challenges and future directions without attempting to standardize every possible requirement in the first version

---

# Action Items

| Action Item | Owner |
|-------------|--------|
| Refine and expand the architecture and consumer diagram to better define QRI scope and interface boundaries. | Claudio Siqueira de Carvalho |
| Continue developing the V2 paper narrative and simplify the overall story compared with the previous draft. | Claudio Siqueira de Carvalho, Yoonho Park |
| Develop a proposed portable baseline capability set derived from existing QRMI and QDMI functionality. | Working Group |
| Evaluate organizing requirements by software stack layer rather than by persona. | Working Group |
| Integrate software-consumer and software-layer discussions into the paper. | Paper Authors |
| Review the Overleaf draft and provide feedback before the next working session. | All Participants |
| Provide Overleaf access to participants who do not yet have access. | Yoonho Park |
| Continue discussion of the remaining QRI themes during the next meeting. | Working Group |
| Consider assigning ownership for major sections (QRMI, QDMI, architecture, requirements, etc.) once the narrative stabilizes. | Claudio Siqueira de Carvalho |

---

# Upcoming Milestones

- **Next QRI working-group discussion:** Next Tuesday
- **ISC abstract submission target:** Approximately two weeks
- **Full paper target:** Approximately December 21

---

# Overall Assessment

The meeting successfully moved the conversation away from individual API details toward the broader question of how QRI should be positioned as a portable quantum resource interface. The strongest outcome was emerging agreement that the paper should focus on capability discovery, portable baseline functionality, software-layer consumers, and clear scope definition, while documenting unresolved topics such as federation, cloud-versus-on-prem deployment differences, and future fault-tolerant resource management as areas for future work.
