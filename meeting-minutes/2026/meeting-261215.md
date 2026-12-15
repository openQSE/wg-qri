# QRI Paper Working Group Meeting Summary

**Key deadlines:**
- **December 17:** Complete 90–95% of the paper for IBM internal clearance.
- **December 18–20:** Final technical review and revisions.
- **December 21:** ISC 2027 paper submission deadline.

## 1. Executive Summary

The QRI working group reviewed the technical contributions, narrative, and remaining work for its paper targeting ISC 2027. The discussion centered on strengthening the paper's justification for a common Quantum Resource Interface (QRI) specification, clearly distinguishing specifications from implementations, and demonstrating sufficient technical contributions to support publication.

Participants generally agreed that **the paper's primary contribution is the systematic comparison of QRMI and QDMI, identifying common capabilities, semantic differences, and functional gaps that inform the development of a future QRI specification**. The paper should emphasize measurable progress toward interoperability rather than claim to deliver a completed specification.

Several improvements were identified:

- **Strengthen the motivation:** Explain why a common specification is preferable to selecting one implementation, relying solely on an interoperability shim, or introducing another competing interface.
- **Emphasize technical contributions:** Highlight the comparative analysis, requirements identification, and workflow demonstrations showing QRMI/QDMI interchangeability.
- **Improve the narrative:** Shorten the introduction, clarify the relationship between openQSE and QRI, and use MPI as an analogy for separating specifications from implementations.
- **Integrate future work:** Incorporate identified gaps and proposed extensions into the technical discussion rather than allowing speculative future work to dominate the paper.
- **Address publication risks:** Ensure sufficient technical depth and compliance with double-blind review requirements.

The group agreed to complete approximately 90–95% of the manuscript by December 17 for IBM internal clearance, followed by independent reviews before the December 21 submission deadline.

Looking beyond the immediate submission, the group discussed developing an initial QRI specification in Q1 2027, supported by continued implementation work and potentially a more comprehensive paper targeting SC 2027.

**Overall outcome:** The group aligned on the paper's core contribution and established writing and review assignments. The primary remaining challenge is presenting the existing technical results as a compelling, coherent contribution within the submission timeline.

## 2. Attendees

The following 11 participants were identified as speakers in the transcript:

1. Yoonho Park
2. Claudio Siqueira de Carvalho
3. Aleksander Wennersteen
4. Amir Shehata
5. Doug Oucharek
6. Yogesh Simmhan
7. Thomas Naughton III
8. Marcel Walter
9. Samuel Richard
10. Eun Kyung Lee
11. Abdur Rahman Hatim

## 3. Meeting Highlights

### A. Clarifying the Paper's Core Contribution

The group converged on positioning the paper as an important step toward a QRI specification rather than presenting a completed specification.

- Table I, comparing QRMI and QDMI capabilities and gaps, was identified as a central technical contribution.
- The analysis establishes common requirements, identifies missing capabilities, and exposes semantic differences.
- Existing workflow demonstrations provide practical evidence that QRMI and QDMI can be interchanged through an integration layer.
- The paper should distinguish the working group's longer-term objective of developing a specification from the immediate contribution of identifying requirements and demonstrating interoperability.

**Key takeaway:** The paper should present concrete findings that advance QRI specification development, while acknowledging that full portability remains an ongoing objective.

### B. Justifying a Common Specification

Doug challenged the group to explain why a new specification is necessary when existing implementations and interoperability shims already provide some portability.

The discussion identified three questions that the paper should address:

1. Why not select either QRMI or QDMI as the common interface?
2. Why not rely on an interoperability shim, similar to the libfabric approach?
3. Why pursue a common specification instead of creating another independent interface?

Participants suggested using MPI as an analogy to illustrate how a common specification enables multiple independent implementations without tying interoperability to a particular technology.

**Key takeaway:** The paper must establish the value of implementation-independent interoperability and explain how the proposed QRI effort builds on existing interfaces without unnecessarily fragmenting the ecosystem.

### C. Strengthening Technical Content

Concerns were raised that the paper might contain too much introduction and future work relative to its technical contributions.

Suggested improvements included:

- Expand the discussion of QRMI/QDMI interoperability demonstrations.
- Better synthesize the comparison results and identified capability gaps.
- Explain how those findings translate into requirements for QRI.
- Distinguish resource-management contracts from device-level contracts.
- Integrate relevant workflow-manager and deployment considerations into the technical discussion.

**Key takeaway:** Strengthening the presentation of existing results should take priority over expanding speculative future work.

### D. Improving the Introduction and Paper Structure

The introduction needs to establish the paper's motivation and contributions earlier.

The group identified several improvements:

- Introduce openQSE earlier and explain its role.
- Clearly distinguish an interface specification from a particular implementation.
- Use MPI to illustrate the value of specification-driven interoperability.
- Explain the methodology of deriving requirements from existing implementations.
- Connect the introduction directly to the comparison results and discussion.

The group also considered consolidating or restructuring the open-questions and future-work sections.

**Key takeaway:** The paper should follow a clearer progression from motivation and methodology to technical findings, implications, and future directions.

### E. Future Work and Technical Roadmap

Several areas were identified for future QRI development:

- **Workflow integration:** Define how QRI interacts with workflow managers.
- **Deployment models:** Address batch-oriented versus service-oriented quantum-resource access.
- **Hardware diversity:** Extend coverage beyond currently represented quantum modalities, including trapped-ion and photonic systems.
- **Additional requirements:** Address capabilities such as telemetry and other site-facing requirements.
- **Specification development:** Translate identified gaps into a concrete interface specification and supporting implementations.

The group discussed producing an initial specification during Q1 2027, with broader technical results potentially forming the basis of an SC 2027 paper.

### F. Double-Blind Review Requirements

Participants discussed the risk that references to implementation repositories could reveal author identities.

A proposed approach was to make supporting code available through an anonymized repository during review, replacing those references with the original repository links after acceptance.

**Key takeaway:** Supporting technical evidence should remain accessible to reviewers without compromising anonymity.

### G. Submission Schedule and Review Process

The group established the following schedule:

- **December 17:** Complete 90–95% of the manuscript and initiate IBM clearance.
- **After December 17:** Conduct independent technical reviews.
- **December 18–20:** Address reviewer feedback and finalize the manuscript.
- **December 21:** Submit the paper.

Yogesh Simmhan, Thomas Naughton III, and Amir Shehata volunteered to review the updated manuscript.

The group acknowledged that major structural changes after internal clearance could be problematic and therefore emphasized completing the substantive revisions before Thursday.

## 4. Action Items

The following assignments reflect explicit commitments and agreed next steps from the meeting.

| # | Action Item | Owner(s) | Target Date |
|---|---|---|---|
| 1 | Revise the introduction to clarify the paper's motivation, methodology, technical contributions, and relationship to openQSE. Incorporate the MPI analogy. | Yoonho Park, Aleksander Wennersteen | Dec. 17 |
| 2 | Revise the discussion of site-facing requirements and identified gaps, including how the findings inform future QRI development. | Samuel Richard | Dec. 17 |
| 3 | Rework the discussion of avoiding a third interface and clarify the distinction between the paper's contributions and the working group's longer-term objectives. | Samuel Richard | Dec. 17 |
| 4 | Document unresolved portability and semantic issues, including assumptions associated with interface capabilities and deployment models. | Claudio Siqueira de Carvalho | Dec. 17 |
| 5 | Draft content describing QRI integration with workflow managers and batch/service deployment models. | Eun Kyung Lee, Abdur Rahman Hatim | Dec. 17 |
| 6 | Add a brief discussion of extending QRI to additional vendors and quantum hardware modalities. | Eun Kyung Lee | Dec. 17 |
| 7 | Evaluate how new material should be integrated into the main technical discussion rather than expanding standalone future-work sections. | Yoonho Park, Aleksander Wennersteen, Samuel Richard | Dec. 17 |
| 8 | Complete the manuscript to approximately 90–95% readiness for IBM internal clearance. | All contributing authors | Dec. 17 |
| 9 | Conduct an independent, end-to-end review of the revised manuscript, focusing on narrative, technical contributions, and clarity. | Yogesh Simmhan, Thomas Naughton III, Amir Shehata | After Dec. 17 |
| 10 | Address reviewer feedback, complete final revisions, and prepare the submission. | Writing team | Dec. 18–20 |
| 11 | Ensure the paper and supporting repositories comply with double-blind review requirements. | Writing team; specific owner not assigned | Before Dec. 21 |
| 12 | Submit the completed paper to ISC 2027. | Submission team; specific owner not assigned | Dec. 21 |

**Note:** December 17 is the group's shared target for manuscript contributions. Some individual assignments were accepted without a separately confirmed deadline.

## 5. Key Decisions and Outstanding Issues

### Decisions and Agreements

1. **Position the paper as progress toward a QRI specification**, not as a completed specification.
2. **Make the QRMI/QDMI comparison and requirements analysis central** to the paper's technical contribution.
3. **Strengthen the rationale for a common specification**, using MPI as an illustrative precedent.
4. **Prioritize technical substance** over lengthy introductory material or speculative future work.
5. **Complete the substantive manuscript by December 17**, followed by independent reviews.
6. **Continue QRI specification development in 2027**, building on the paper's findings.

### Outstanding Issues

| Issue | Remaining Question |
|---|---|
| Specification scope | How precisely should QRI define capabilities, signatures, and semantics? |
| Portability | What additional evidence is needed beyond existing QRMI/QDMI interchangeability demonstrations? |
| Interface convergence | How can QRI promote convergence without introducing another competing interface? |
| Paper structure | Should open questions and future work be consolidated or integrated into the technical discussion? |
| Technical depth | Are the comparison and interoperability demonstrations sufficiently developed for an ISC main-track submission? |
| Anonymization | How should implementation evidence and repository references be presented under double-blind review? |

These issues were discussed but not fully resolved during the meeting.

## 6. Immediate Priorities

Given the December 17 internal deadline, the most important priorities are:

**Priority 1: Establish a coherent technical narrative**
- Finalize the introduction and specification motivation.
- Clearly articulate the paper's concrete contributions.
- Align the comparison and discussion sections with those contributions.

**Priority 2: Strengthen the technical evidence**
- Highlight the QRMI/QDMI comparison and demonstrated interoperability.
- Explain the significance of identified gaps.
- Connect the findings to QRI requirements.

**Priority 3: Complete assigned contributions**
- Integrate the requirements discussion.
- Add workflow-manager and deployment-model material.
- Resolve outstanding structural issues.

**Priority 4: Prepare for independent review**
- Complete the near-final manuscript by December 17.
- Hand it to Yogesh, Thomas, and Amir.
- Incorporate feedback before December 21.

### Overall Assessment

The meeting established a clear direction for completing the QRI paper. The group has substantial technical material, including comparative analysis and interoperability demonstrations, but must sharpen how these results are presented.

**The critical success factor is demonstrating that the work provides a concrete foundation for a common QRI specification, rather than simply comparing two existing interfaces or proposing future research.**

With the writing assignments established and three independent reviewers identified, the group has a workable path toward the December 21 submission deadline.
