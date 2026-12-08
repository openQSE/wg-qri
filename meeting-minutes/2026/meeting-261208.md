# Executive Summary

The meeting focused on advancing the OpenQSE Quantum Resource Interface (QRI) paper intended for ISC submission. The group reviewed progress on the paper, refined the core thesis, discussed submission timelines and organizational clearance requirements, and aligned on the overall message of the paper. The consensus was to position the paper as an exploration of the need for a portable Quantum Resource Interface specification, using experiences integrating and comparing QRMI and QDMI as evidence rather than attempting to define a complete specification.

The team also assigned writing responsibilities, established timelines for abstract and paper development, agreed to collect author nominations through Slack, and discussed several technical topics including data normalization, security, admission control, telemetry, and resource allocation models.

# Attendees

- Yoonho Park
- Eun Kyung Lee
- Claudio Carvalho
- Andrea Casotto
- Abdur Rahman Hatim
- Marcel Walter
- Lukas Bergholtz
- Amir Shehata
- Samuel Richard
- Doug Oucharek

# Key Highlights

## Paper Direction and Thesis

- The paper will focus on deriving requirements for a portable Quantum Resource Interface specification by comparing and integrating QRMI and QDMI through OpenQSE efforts.
- The working thesis is that integrating multiple quantum resource interfaces behind a common abstraction exposes common requirements, gaps, and areas of divergence that can inform a future portable standard.
- The group agreed the paper should explain why a QRI specification is needed and what has been learned so far, rather than attempting to fully specify the standard.

## Submission Planning and Clearance

- Organizational clearance requirements were discussed:
  - Abstract substantially complete by December 10.
  - Paper substantially complete (~90%) by December 17.
- No participant identified publication-clearance delays that would jeopardize the planned schedule.

## Author Management

- The team agreed that author names and author ordering must be determined before submission.
- Contributors interested in authorship will be asked to identify themselves through a Slack thread.

## Simplification of Requirements

- Multiple participants felt that presenting 15 evaluation axes is too complex, particularly in the abstract.
- The group discussed consolidating requirements into higher-level categories such as:
  - Admission
  - Job Management
  - Device Introspection
  - Telemetry
- Detailed axes may remain in tables or appendices while higher-level categories drive the narrative.

## User-Centric Perspective

- The specification should be driven by user requirements rather than implementation concerns.
- A primary goal should be allowing applications to move between providers without requiring significant code changes.
- Provider implementation details should generally remain outside the paper’s central narrative.

## Technical Discussion Areas

### Data Normalization

- Discussion centered on whether data normalization should be treated as:
  - A core aspect of the specification.
  - A reusable implementation layer shared across frameworks.
- The topic was deemed important enough to warrant discussion in the paper.

### Security and Admission Control

- Security, authentication, authorization, and admission control were identified as important future requirements.
- While not yet fully developed, these topics should be acknowledged as part of the vision and future evolution of a portable QRI.

### Resource Sharing

- The team discussed extending the model beyond simple exclusive allocation of QPUs to support time-sharing and fractional use models.
- This was viewed as an emerging requirement that belongs more naturally in specification discussions than implementation details.

## Paper Structure

- Participants expressed concern that the paper currently contains too many sections and may be difficult to navigate.
- Suggestions included:
  - Reducing section count.
  - Merging limitations and future work into larger sections.
  - Keeping the narrative focused and concise.

# Action Items

| Action | Owner |
|----------|----------|
| Draft and post the paper abstract to Slack for review. | Claudio Siqueira de Carvalho |
| Create a Slack thread for collecting potential authors. | Claudio Siqueira de Carvalho |
| Develop criteria and ordering approach for authorship. | Project team led by Shehata, Amir and Claudio Siqueira de Carvalho |
| Draft OpenQSE/QRI working group and framework background section. | Shehata, Amir and Doug |
| Draft subsection 4B (OpenQSE-related narrative). | Doug |
| Draft QDMI background/introduction content. | Marcel Walter and/or QDMI contributors |
| Add discussion of data normalization to the paper. | Paper authors |
| Evaluate consolidation of 15 axes into a smaller set of high-level categories. | Claudio Siqueira de Carvalho and contributors |
| Simplify paper structure and reduce total section count where possible. | Paper authors |
| Review and provide feedback on the abstract through Slack. | All contributors |
| Support rapid abstract review cycle across time zones, including Asia coverage. | Abdur Rahman Hatim and team |

# Overall Assessment

The meeting achieved strong alignment on the paper's central message: **the goal is to justify the need for a portable Quantum Resource Interface specification and document lessons learned from QRMI/QDMI integration work, not to define the final specification itself.** The group converged on simplifying the paper, maintaining a user-focused perspective, accelerating abstract development, and establishing clear ownership for remaining writing tasks.
