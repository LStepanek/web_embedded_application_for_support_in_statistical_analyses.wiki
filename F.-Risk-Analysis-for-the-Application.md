This page provides a **risk analysis** of the Shiny application, identifying potential **project and product risks**, along with their **mitigation strategies** and estimated **mitigation effectiveness**.

**Note:** The risks, impacts, and mitigation effectiveness ratios are **estimates** derived from industry standards, best practices, and published sources, particularly NIST 800-30. Actual effectiveness may vary depending on the implementation and environment.

---

## Project Risks

| Risk Name                  | Description                                                           | Impact (1–3) | Probability (%) | Importance (higher = more severe) | Owners       | Plan for Mitigation                                                                 | Mitigation Effectiveness |
|---------------------------|-----------------------------------------------------------------------|---------------|------------------|-------------|--------------|--------------------------------------------------------------------------------------|---------------------------|
| Loss of a Team Member     | A team member becomes unavailable permanently or for a long time.     | 3             | 50               | 1.5         | Entire Team  | Document processes, shared codebase, regular backups, task rotation.               | ↓ 60% (→ 0.6)             |
| Inability to Meet Deadlines | Time constraints across the team lead to delays.                    | 3             | 80               | 2.4         | Entire Team  | Break work into sprints, prioritize core features, assign time buffers.            | ↓ 50% (→ 1.2)             |
| Unbalanced Team Activity  | Disparity in workload distribution leads to delays and frustration.   | 2             | 70               | 1.4         | Entire Team  | Agile retrospectives, progress tracking, equal task assignment.                    | ↓ 70% (→ 0.42)            |
| Ineffective Communication | Misunderstandings or missed updates cause redundant or faulty work.   | 3             | 60               | 1.8         | Entire Team  | Weekly syncs, use shared tools (e.g., Teams, WhatsApp), and written records.         | ↓ 70% (→ 0.54)            |
| Key R Developer Unavailable | Lubomír, who is central to R/Shiny development, would become unavailable. | 3             | 20               | 0.6         | Entire Team | Cross-train other members; ensure knowledge sharing and code review routines.       | ↓ 70% (→ 0.18)            |
| New Team Member Integration | A new member joins the team but may slow development during onboarding.    | 2             | 20               | 0.4         | Entire Team  | Share knowledge, maintain clear documentation, regular meetings, use pair programming, mentoring and shadowing for onboarding, delegate non-critical tasks.  | ↓ 50% (→ 0.2)             |

## Product Risks

| Risk Name                        | Description                                                                 | Impact (1–3) | Probability (%) | Importance (higher = more severe) | Owners         | Plan for Mitigation                                                                                  | Mitigation Effectiveness |
|----------------------------------|-----------------------------------------------------------------------------|---------------|------------------|-------------|------------------|--------------------------------------------------------------------------------------------------------|---------------------------|
| Competitive Software Emerges     | A similar or better app reduces relevance of your solution.                | 2             | 50               | 1.0         | Entire Team      | Highlight unique features; adapt quickly; focus on niche value.                                      | ↓ 60% (→ 0.4)             |
| Poor Architecture Design         | Weak backend or UI design makes future improvements hard.                  | 3             | 50               | 1.5         | Development Lead | Conduct architecture reviews; apply modular design; consult best practices.                           | ↓ 66% (→ 0.51)            |
| Dependency on Unsustained Library | A critical R package is no longer maintained.                              | 3             | 40               | 1.2         | Developers       | Track library activity; reduce library dependency by means of writing a low-level, mostly library-independent code, reduce tight coupling; identify backup options early.                         | ↓ 50% (→ 0.6)             |
| Hosting Limitations              | Free Shiny servers have usage limits, restricting public access or scaling. | 2             | 70               | 1.4         | Deployment Lead  | Test multiple providers (shinyapps.io, Posit Cloud, self-hosting); (hypothetically) plan upgrade budget.               | ↓ 50% (→ 0.7)             |


## **Poorly Specified / Not Met / Unrealistically Defined Requirements**

- **Undefined Non-Functional Requirements (NFR)**
  - *Details*: Non-functional aspects like performance, scalability, security, or usability are not clearly defined at the beginning.
  - *Symptoms*: Difficulty evaluating success, unstable architecture, unmet stakeholder expectations.
  - *Mitigation*: Define key NFRs early; validate them with stakeholders; include them in the backlog and design reviews.

- **Performance Bottlenecks**
  - *Details*: Requirements around performance are vague or too ambitious, leading to slow responses or high memory usage.
  - *Symptoms*: Poor user experience, failure under real-world data loads.
  - *Mitigation*: Optimize reactivity, use efficient data structures (`data.table`), cache results, and consider load-balanced deployment.

- **UI Freezing**
  - *Details*: Real-time responsiveness or interactive features are expected without accounting for backend processing limits.
  - *Symptoms*: Unresponsive interface during heavy operations.
  - *Mitigation*: Use asynchronous processing (e.g., `shiny.futures`), server-side computation, loading indicators.

- **Unrealistic Hosting Expectations**
  - *Details*: Assumptions are made that the app can be hosted on free or minimal-cost plans without performance trade-offs.
  - *Symptoms*: Unexpected app downtime, blocked access due to monthly usage caps.
  - *Mitigation*: Evaluate hosting limits early; plan for scalable hosting (e.g., shinyapps.io Pro, Docker on AWS).

- **Dependency Risks Not Considered in Requirements**
  - *Details*: No contingency for the sudden discontinuation of a critical library or package.
  - *Symptoms*: Broken features, inability to deploy or update app.
  - *Mitigation*: Monitor dependency health, design abstraction layers, identify replacement options proactively.

- **Ambiguous or Incomplete Security Requirements**
  - *Details*: Assumptions that users won't attempt injection or DoS attacks without defining explicit security constraints.
  - *Symptoms*: Vulnerability to code injection or server overload.
  - *Mitigation*: Sanitize inputs, implement rate-limiting, follow secure coding practices.

- **Data Upload Limitations Ignored**
  - *Details*: No requirement boundaries set for file size, format, or validation logic.
  - *Symptoms*: Crashes or excessive memory usage during uploads.
  - *Mitigation*: Define file constraints and implement client/server-side checks.

- **Browser Compatibility Not Specified**
  - *Details*: UI requirements assume universal browser compatibility without defining supported platforms.
  - *Symptoms*: Layout/UI breaks in some browsers.
  - *Mitigation*: Define supported browsers and test early across platforms.

- **Inadequate Error Handling Requirements**
  - *Details*: Lack of specifications for user feedback or how the app should respond to invalid input.
  - *Symptoms*: Users confused by silent failures or missing messages.
  - *Mitigation*: Design and document error-handling scenarios; validate via usability testing.

- **Unclear Expectations Around Team Availability and Roles**
  - *Details*: Assumes availability of key developers (e.g., Lubomír) or balanced contributions without formal role definitions.
  - *Symptoms*: Project delays due to key personnel absence or workload imbalance.
  - *Mitigation*: Cross-training, role documentation, and project tracking tools.

- **Lack of Specification for Version Control and Data Backup**
  - *Details*: Project requirements don’t define how data versions are managed or user progress is stored.
  - *Symptoms*: Lost work, confusion over code versions or results.
  - *Mitigation*: Define Git strategy, autosave features, and data export functionality.

- **No User-Focused Requirement Specification**
  - *Details*: App assumes correct use by informed users without accounting for misuse or misunderstanding.
  - *Symptoms*: User errors, invalid analyses, frustration.
  - *Mitigation*: Provide clear instructions, validate inputs, and use tooltips or onboarding flows.



---

EDIT: The version below is the risk analysis as of February, 2025.

<del>

## **1. Technical Risks**

| Risk | Priority | Potential Symptoms | Plan for Mitigation | Mitigation Effectiveness (%) |
|------|----------|--------------------|----------------------|------------------------------|
| **Performance Bottlenecks** | High | Slow response time, high memory usage | Optimize **reactivity**, use **data.table**, cache results, and deploy with **Shiny Server Pro** or **Docker + Load Balancer** | 60% |
| **Data Upload Limitations** | Medium | App crashes with large files, high memory usage | Implement **file size limits**, client-side processing, and **asynchronous file handling** (`future` package) | 70% |
| **UI Freezing** | Medium | Unresponsive UI during computations | Use **async processing** (`shiny.futures`), **loading indicators**, or move computations **server-side** | 75% |
| **Browser Compatibility Issues** | Low | UI elements not working in some browsers | Test across multiple browsers, apply **progressive enhancement** for JavaScript components | 50% |

---

## **2. Security Risks**

| Risk | Priority | Potential Symptoms | Plan for Mitigation | Mitigation Effectiveness (%) |
|------|----------|--------------------|----------------------|------------------------------|
| **Code Injection** | High | Execution of unintended R code, security breaches | Sanitize all inputs, disable `eval(parse(text=...))`, escape user inputs | 85% |
| **Denial-of-Service (DoS) Attacks** | High | Server overload, app unresponsive | Implement **rate limiting**, monitor logs, use **cloud-based security (AWS, Cloudflare)** | 75% |

---

## **3. Operational Risks**

| Risk | Priority | Potential Symptoms | Plan for Mitigation | Mitigation Effectiveness (%) |
|------|----------|--------------------|----------------------|------------------------------|
| **User Errors & Misuse** | Medium | Users upload wrong file types, incorrect settings | Provide **clear instructions**, input validation, and detailed **error messages** | 65% |
| **Data Loss & Version Control Issues** | Medium | User progress lost, missing datasets | Enable **autosaving**, implement **GitHub version control**, allow **data export** | 70% |
| **Hosting & Downtime Issues** | Low | Service interruptions, app unavailable | Deploy backups on **AWS, Shiny Server, Docker**, monitor uptime | 50% |

---

## **4. Summary**
- **High Risks:** Performance bottlenecks, security vulnerabilities (e.g., code injection, DoS attacks).
- **Moderate Risks:** User errors, UI freezing, data upload limits, data loss.
- **Low Risks:** Browser compatibility, hosting downtime (if managed properly).

</del>
---

## **5. Sources and References**
- **NIST 800-30:** Guide for Conducting Risk Assessments [(NIST)](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) -- used for the priority and mitigation effectiveness estimation
- **OWASP Risk Rating Methodology:** [(OWASP)](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology)
- **Cloudflare DoS Protection Reports:** [(Cloudflare Security)](https://www.cloudflare.com/ddos/)

These sources provide the basis for risk assessment and mitigation strategies. The effectiveness of mitigation measures is subject to real-world conditions and implementation quality.

