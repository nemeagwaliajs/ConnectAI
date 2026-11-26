# ConnectAI — Product Requirements Document (MVP)

## 1. Overview

**Problem.** Members of faith-based learning communities often watch sermons, conferences, or educational sessions without a structured way to turn what they learn into action or connect with peers pursuing similar applications.

**Target user.** An individual participant in a faith-based learning community, initially a Koinonia community member.

**Core job.** A participant enters learning content, receives three key ideas and three application questions, submits responses, and discovers relevant participants based on those responses.

**Riskiest assumption.** Participants find AI-assisted insights and personalized matching relevant enough to support engagement beyond passive consumption.

**First user-test success signal.** [ASSUMPTION] In a moderated first test with at least 5 consenting participants, at least 4 complete the content-to-match journey without researcher intervention, and at least 3 rate the usefulness of the generated ideas and displayed matching results at 4 or 5 on a 1–5 scale. Record when no match is available; do not count a fabricated match as success.

## 2. Scope

**In scope (Must):** Enter an identifier; input content; generate three ideas; generate three application questions; collect responses; persist participant records; calculate pairwise similarity from responses; display qualifying matches; clearly display when there are no qualifying matches; validate empty/oversized submissions.

**Won't (this version):** Live video transcription, real-time chat, payments, social-network integration, native mobile apps, advanced account authentication, automatic scraping of external content, or externally hosted multi-user synchronization.

**Prioritization rationale.** Chat (FR-011) and authentication (FR-012) are Won't because neither is needed to test whether participants value the insight-and-matching journey. Refinement questions, rich profiles, and share/export capabilities are Should/Could for later versions; they are not necessary for the first test.

## 3. Functional Requirements (FR)

| ID | Priority | User story | Requirement (EARS syntax) | Acceptance criteria (Given/When/Then) |
| --- | --- | --- | --- | --- |
| FR-001 | Must | As a participant, I want to enter my name so that my contributions are identifiable. | When a participant submits a name, the system shall associate that nonblank name with their participant record. | Given a new session, when `Sarah` submits her name, then the active participant record has name `Sarah`. |
| FR-002 | Must | As a participant, I want to enter content so that I can reflect on it. | When a participant submits content of 20–5,000 characters, the system shall accept it for processing. | Given a signed-in-by-name participant, when they submit 120 characters of session notes, then the content is accepted for processing. |
| FR-003 | Must | As a participant, I want three ideas so that I can identify main takeaways. | When valid content is processed, the system shall display exactly three distinct key ideas derived from that content. | Given session notes on service, leadership, and prayer, when processing completes, then exactly three nonempty ideas are displayed. |
| FR-004 | Must | As a participant, I want reflection prompts so that I can plan application. | When valid content is processed, the system shall display exactly three application questions tied to that content. | Given the same session notes, when processing completes, then exactly three nonempty questions are displayed. |
| FR-005 | Must | As a participant, I want to answer the questions so that my priorities can be represented. | When a participant submits answers to the three displayed questions, the system shall associate all three answers with their participant record. | Given three displayed questions, when `Sarah` submits `Mentor youth`, `Organize volunteers`, and `Meet monthly`, then the participant record contains those three answers. |
| FR-006 | Must | As a participant, I want my responses saved so that I can be compared with others. | When a valid participant record is submitted, the system shall persist the name, content, generated outputs, and answers in local storage. | Given a saved record for `Sarah`, when the app restarts and records are loaded from the same storage file, then `Sarah` and her three answers are present. |
| FR-007 | Must | As a participant, I want similarity scores so that relevant peers can be identified. | When at least two participant records contain answers, the system shall calculate a deterministic similarity score from 0 to 100 for each other participant using normalized answer text. | Given `Sarah` and `David` have identical normalized answer sets, when comparison runs, then their score is 100; given no overlapping terms, then the score is 0. |
| FR-008 | Must | As a participant, I want to see relevant peers so that I can identify possible collaborators. | When similarity results include other participants with scores at or above 20, the system shall display their names and scores in descending score order, excluding the current participant. | Given `Sarah` has matches `David: 80` and `Anna: 40` and self-score `100`, when results display, then `David (80)` appears above `Anna (40)` and `Sarah` is absent. |
| FR-009 | Must | As a participant, I want accurate no-match feedback so that I do not assume a connection exists. | If no other participant reaches the similarity threshold of 20, then the system shall display `No relevant matches found yet.` | Given `Sarah` has no qualifying peer, when she views matching results, then the no-match message appears and no match is invented. |
| FR-010 | Must | As a participant, I want invalid entries rejected so that the app does not generate misleading results. | If a name is blank, content is outside 20–5,000 characters, or any answer is blank or exceeds 1,000 characters, then the system shall reject submission with a field-specific message. | Given an empty name, when submission occurs, then `Enter a name` appears; given 5,001 content characters, then `Content must be 20–5,000 characters` appears; given an empty answer, then `Answer all three questions` appears. |
| FR-011 | Won't | As a participant, I want to message matches directly so that I can coordinate. | Where messaging is enabled in a future version, the system shall permit a participant to send a message to a consenting match. | Given the MVP, when matching results appear, then no in-app messaging control is present. |
| FR-012 | Won't | As a participant, I want an account so that access is personalized. | Where account authentication is enabled in a future version, the system shall require authentication to view private profiles. | Given the MVP, when the app starts, then no password or account signup is required. |

**Matching definition for this MVP.** [ASSUMPTION] Tokenize all three answers together by lowercasing, stripping punctuation, removing blank tokens and common stop words, and treating the remaining terms as a set. Similarity = `round(100 × |intersection| / |union|)` (Jaccard similarity); return 0 when the union is empty. Exclude self from results. A score of 20 or higher qualifies as a match. This is a transparent baseline for verification and is **not** described as a validated AI semantic matching model. AI-assisted content generation and deterministic text matching are separate components.

## 4. Non-functional Requirements (NFR)

- **NFR-001 (Performance):** [ASSUMPTION] On a local laptop, reading and ranking 100 stored participant records completes within 2 seconds in 95 of 100 timed runs, excluding model-generation latency.
- **NFR-002 (Responsiveness):** [ASSUMPTION] The UI displays a processing indicator during idea/question generation; if the model call exceeds 30 seconds, show a retryable timeout message rather than hanging indefinitely.
- **NFR-003 (Reliability):** All automated acceptance tests covering FR-001 through FR-010 pass before an implementation is reported complete.
- **NFR-004 (Accessibility):** [ASSUMPTION] Every text input has a visible label and all primary tasks can be performed using keyboard-only navigation in the Streamlit interface.
- **NFR-005 (Privacy):** Participant records remain in an ignored local SQLite file; no interview data or real participant records are committed to Git. Display a notice that this MVP is for consenting test participants, not confidential information.
- **NFR-006 (Failure handling):** If an external AI service is unavailable or its credentials are missing, the UI shows a clear error and does not claim generated content was produced. Previously saved records remain accessible.

## 5. Data Requirements (DR)

| ID | Data item | Source and format | Storage / privacy |
| --- | --- | --- | --- |
| DR-001 | Participant name/identifier | Participant input; UTF-8 text, 1–80 characters | Local SQLite, not Git; pseudonyms preferred. |
| DR-002 | Learning content/session notes | Participant input; UTF-8 text, 20–5,000 characters | Local SQLite, not Git; no private or third-party sensitive content. |
| DR-003 | Key ideas | AI-generated array of three strings | Local SQLite linked to source content. |
| DR-004 | Application questions | AI-generated array of three strings | Local SQLite linked to source content. |
| DR-005 | Three answers | Participant input; three UTF-8 strings, 1–1,000 characters each | Local SQLite; user consent required for peer comparison. |
| DR-006 | Match score | Derived integer, 0–100, calculated from answers | Recalculate when requested; no need to store permanently. |
| DR-007 | Participant record ID and timestamps | App-generated UUID string and ISO 8601 UTC timestamps | Local SQLite; used to identify and retrieve records. |

**AI data boundary.** [ASSUMPTION] If using an external LLM API, only user-submitted learning content is sent for generating ideas/questions after the user has been informed; names and participant answers are not sent to that service. API keys are never stored in the database or repository.

## 6. Tools and Technology (TT)

| ID | Technology | Purpose and reason |
| --- | --- | --- |
| TT-001 | Python 3.12 | Well-supported beginner-friendly language for the existing prototype. |
| TT-002 | Streamlit | Provides the existing local web UI with minimal front-end code. |
| TT-003 | Python standard-library `sqlite3` | Persistent, local, lightweight storage without a server. |
| TT-004 | Python standard-library `re` | Normalization and matching tokens without extra dependencies. |
| TT-005 | `pytest` | Automated tests mapping directly to acceptance criteria. |
| TT-006 | Optional configured LLM API client via environment variables | Produces three context-specific ideas and questions; credentials are never hard-coded. |
| TT-007 | VS Code, Git, GitHub Copilot | Develop, review, test, and version the app. |

**Development convention.** Keep the existing Streamlit app and matching module where practical. Use small named functions for validation, generation, persistence, and matching rather than replacing working code without reason.

## 7. Assumptions and Open Questions

**Assumptions (to confirm during implementation/user test):**
1. [ASSUMPTION] A 5-person first test and the completion/usefulness targets above are appropriate initial measures, not established research results.
2. [ASSUMPTION] Text-input limits of 20–5,000 characters for content and 1–1,000 per answer balance usability and studio scope.
3. [ASSUMPTION] Jaccard token overlap with a score threshold of 20 is adequate as a transparent initial matching baseline; it must be user-tested, not portrayed as semantic understanding.
4. [ASSUMPTION] The UI will use Streamlit, Python 3.12, local SQLite, and `pytest`, adapting the existing code where possible.
5. [ASSUMPTION] An external LLM service is optional/configurable, and content transmission will be disclosed to users before calling it.
6. [ASSUMPTION] The measurable performance, accessibility, and timeout thresholds above are initial MVP goals.
7. [ASSUMPTION] Tests use pseudonyms/synthetic notes with consent; no confidential interview data is copied into the repository.

**Open questions:** Which configured LLM (if any) does the current prototype use? Does the current app already persist to SQLite or a different local format? Do existing matching scores follow a different algorithm? How will consent and data deletion be handled for testing beyond a local prototype? These items require checking the current repository before claiming that the app already complies.
