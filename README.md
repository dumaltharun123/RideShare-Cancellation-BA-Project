# RideShare Cancellation Reduction — Business Analysis Case Study

A Business Analysis portfolio project examining frequent post-acceptance driver cancellations (~24% baseline) on a ride-hailing platform, identifying the root cause, and defining vendor-agnostic requirements to reduce cancellations and rider wait times.

## 1. Problem Statement & Root Cause
* **Business Problem:** Frequent driver cancellations after accepting rides caused long rider wait times, lost revenue, shrinking market share, and brand damage.
* **Symptom vs. Root Cause:** Post-acceptance cancellations were only the **symptom**. Using 5-Whys analysis, the **root cause** was identified as **hidden drop-off destinations** prior to ride acceptance, forcing drivers to accept blindly and cancel later.

## 2. Proposed Solution & Key Requirements
* **Business Requirements:** Cut post-acceptance cancellations and rider wait times using dynamic real-time GPS driver matching (kept vendor-agnostic).
* **Functional Requirements:** Show upfront trip details (destination area, distance, estimated fare) before acceptance; auto-reassign declined requests to the next driver; log pre-accept declines separately from post-accept cancellations.
* **Non-Functional Requirements:** Sub-2-second matching engine latency (p95), 99.9% peak-hour reliability, and privacy masking (exact street number hidden until acceptance).

## 3. Target Success Metrics (KPIs)
| KPI | Baseline | Target |
| :--- | :--- | :--- |
| Post-Acceptance Cancellation Rate | ~24% | < 8% |
| Average Rider Wait Time (ETA) | 8.4 min | < 6.3 min (-25%) |
| Matching Engine Latency (p95) | 3.2 sec | < 2.0 sec |
| Matching Engine Reliability | 98.5% | 99.9% |

## 4. Repository Structure
* `01_Problem_Statement_and_RCA.docx` — Problem framing, symptom vs. root cause, and 5-Whys analysis
* `02_BRD_and_Requirements.docx` — Concise BRD covering BR, FR, and NFR specifications
* `03_Process_Flows/` — `As_Is_Process.drawio` (blind dispatch) and `To_Be_Process.drawio` (upfront details + auto re-dispatch)
* `04_User_Stories_and_RTM.xlsx` — User stories with Acceptance Criteria + Requirements Traceability Matrix & UAT scenarios
* `Project_Summary.pdf` — 1-page executive overview for quick screening

## 5. Tools & Methods Used
* **BA Techniques:** 5-Whys Root Cause Analysis, Requirements Elicitation, BRD Writing, User Stories (Given-When-Then), RTM & UAT
* **Tools:** draw.io, Microsoft Word, Microsoft Excel
