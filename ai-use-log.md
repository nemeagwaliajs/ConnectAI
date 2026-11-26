# ConnectAI — AI-Use Log (Part B)

| Date | Tool / version | Use | Prompt summary | Outcome |
| --- | --- | --- | --- | --- |
| 2026-11-26 | ChatGPT (GPT-6) | Requirements drafting, critique, MVP scoping, Copilot instructions | Use the confirmed ConnectAI venture brief and MSAE 510 Part B B1–B6 instructions; produce a PRD with EARS requirements, Given/When/Then tests, measurable NFRs, data and technology requirements; critique ambiguities; cut to at most 10 Musts; write Copilot instructions under 50 lines. | Prepared `docs/prd.md` and `.github/copilot-instructions.md`. Assumptions and pending verification are explicitly identified. |

**Additional required entries:** Add the date, tool/model version, exact prompts, and results for any prior ChatGPT, Copilot, or other AI sessions used to develop ConnectAI. Do not invent earlier prompt text or model versions. Do not include private participant details.

## B4 reviewer record (summary)

| Issue identified | Resolution in final PRD |
| --- | --- |
| A matching score could be interpreted as semantic similarity without a defined algorithm. | Specified normalized token Jaccard overlap and an explicit threshold; identified as baseline rather than validated AI. |
| A participant might match themselves. | Explicitly excluded self in FR-008 and tests. |
| No relevant matches could be shown as a false positive. | Added clear no-match behavior in FR-009. |
| Empty or very large input might be accepted. | Added precise constraints and messages in FR-010. |
| Records might disappear on app restart. | Added local persistence and restart criterion in FR-006. |
| Missing credentials or network connectivity may cause invented content. | Added failure handling in NFR-006. |
| Chat and authentication exceed the core experiment. | Moved to Won't (this version). |

## B5 MVP scope decision

Only FR-001 through FR-010 are Must. FR-011 (in-app messaging) and FR-012 (authentication) remain Won't because the first experiment measures the content-to-action-to-match journey, not communication or account management.
