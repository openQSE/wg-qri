# openQSE QRI Workstream: Meeting Summary

**Date:** December 21, 2026

**Focus:** Final review of the ISC HPC paper, publication plans, and next steps toward a QRI specification.

## Executive Summary

The workstream completed a near-final review of its ISC HPC manuscript on quantum resource interoperability, drawing on QRMI and QDMI. The group refined the paper title to emphasize interoperability and HPC while avoiding the implication that the paper already delivers a complete interface specification. Remaining pre-submission work centers on checking title-to-text consistency and improving Figures 1 and 2. Table 2's caption was clarified during the meeting.

The group agreed to pursue an arXiv preprint and broader sharing, based on the ISC policy language discussed during the call permitting preprints, while keeping the conference's double-blind submission separate. After the holidays, the workstream intends to work through Doug's themes and develop a draft QRI specification. A QRMI C-facing API and related Slurm/Flux integration efforts could provide concrete artifacts for technical review.

## Attendees

*Participants identified by speaking in the transcript (not necessarily a complete attendance roster):*

- Yoonho Park
- Greg Arteen
- Abdur Rahman Hatim
- Claudio Siqueira de Carvalho
- In-Saeng Suh
- Lukas Burgholzer
- Samuel Richard
- Doug Oucharek
- Amir Shehata
- Eun Kyung Lee

**Not present:** Yogesh, whose manuscript comments were discussed; Hatim reported that he was traveling.

## Highlights

### 1. Manuscript title and scope
- Participants favored retaining QRMI and QDMI in the title and making the HPC context explicit.
- **Interoperability** was considered more accurate than **portability**; the group also questioned whether **specification** overstates a paper that primarily analyzes existing interfaces, gaps, and requirements.
- A revised title was provisionally favored, with a final check requested for consistency with the manuscript. The precise final title cannot be established from the spoken transcript alone.
- Samuel noted that future work should distinguish functional requirements from non-functional requirements more explicitly.

### 2. Figures and Table 2
- **Figure 1:** Align the device-discovery label; remove an inconsistent parenthetical “implementation” label; standardize vendor/provider terminology; and show different vendor deployment models (on-premises and cloud) clearly.
- **Table 2:** The group chose to classify an ambiguous capability as applying to **both** resource and device contracts. The caption was revised to explain the requirements and status columns more clearly, with status describing existing support rather than validation.
- **Figure 2:** Its text-heavy layout could be mistaken for body text. The group favored adding boxes or similar visual boundaries to distinguish it as a figure.

### 3. Submission and preprint
- The paper was close to submission, with less than a day remaining at the time of the meeting.
- The group agreed to start an **arXiv** posting process after discussing ISC language indicating that preprints do not make a paper ineligible. The arXiv manuscript would include authors, unlike the anonymized conference submission.
- The preferred arXiv classification was **quant-ph** as primary, with **emerging technologies** and **distributed/parallel computing** considered for cross-listing.
- Broader sharing beyond the openQSE working-group leads was supported in conjunction with preprint posting.

### 4. Work after submission
- The workstream plans to revisit **Doug's themes** after the holidays and use them to move from requirements toward a draft QRI specification.
- Amir described ongoing work to rewrite a framework in **C**, potentially exposing a **C-facing QRMI API** analogous in approach to QDMI. This could make proposed interfaces concrete enough for collaborative review and pull requests.
- Greg described related **C/Lua**, **Slurm**, and **Flux** work and offered to share experience. The group discussed inviting him to a focused workstream session and a broader openQSE seminar.
- Amir also mentioned a QFw Slurm cluster and a potential move into the openQSE organization, complementing Flux-oriented testing.

## Action Items

| # | Action | Owner | Timing / status |
|---|---|---|---|
| 1 | Conduct a final review of the manuscript and title; check that “interoperability,” “portability,” HPC, and the claimed scope are consistent throughout. Raise any issues in the team channel. | All authors; Yoonho to coordinate | Before ISC submission |
| 2 | Review Yogesh's incorporated comments in more detail and post any remaining concerns. | Abdur Rahman Hatim | Within hours of the meeting / before submission |
| 3 | Update Figure 1: label alignment, removal of inconsistent parenthetical, vendor terminology, and clearer deployment-model examples. | Claudio Siqueira de Carvalho | Before submission |
| 4 | Apply the agreed **both resource and device contracts** classification in Table 2. | Yoonho Park | Before submission |
| 5 | Improve Figure 2's visual separation, for example by boxing text elements. | Claudio Siqueira de Carvalho | Before submission |
| 6 | Initiate arXiv posting with author attribution; target quant-ph as primary and suitable cross-listings, and coordinate broader sharing. | Yoonho Park | Following manuscript finalization; no firm date stated |
| 7 | Resume discussion of Doug's themes and develop a draft QRI specification. | QRI workstream | After the holidays |
| 8 | Bring the emerging C-facing QRMI API into the specification discussion for concrete feedback. | Amir Shehata and QRMI contributors | Future work; no date set |
| 9 | Explore a focused technical discussion and broader seminar on Greg's Slurm/Flux-related work. | Yoonho Park and Amir Shehata, with Greg Arteen | Future work; no date set |

*Note: Actions 8 and 9 reflect proposed follow-up directions rather than firm deadlines or scheduled meetings. The summary is based on the meeting transcript, not an independently verified submission or publication status.*
