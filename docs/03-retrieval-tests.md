# Part 3 — Retrieval Test Results

**Tool:** Dify Knowledge → Retrieval Testing (Inverted Index, Top K = 4), plus the Knowledge Retrieval node's LAST RUN in the Chatflow.
**Method:** For each question, check whether the chunk that holds the expected answer (from the Test Set in [05-evaluation-improvement.md](05-evaluation-improvement.md)) is retrieved, and at which rank.

| # | Query | Expected chunk | Retrieved (in order) | Correct chunk retrieved? | Rank | Notes |
|---|---|---|---|---|---|---|
| TC01 | How many characters must my password have? | S2 §2.1 item "minimum of 10 characters" (Chunk-08) | S2 §2.8, §2.2, §2.10, §2.3 | ❌ | — | Wrong chunks match `must` + lowercase `password`; Chunk-08 only has `Password` (capital) |
| TC01-b | How many characters must my **P**assword have? | same | **S2 §2.1 Chunk-08**, §1.3, §2.3, §2.1 Chunk-07 | ✅ | 1 | Confirms keyword matching is case-sensitive |
| TC02 | Can I use Oracle Java on my University laptop? | S1 §8.1 "does not permit the download or use of Oracle Java in the University environments" | S1 §8.5 (0.64), §8.8 (0.48), §2.16 (0.19), §2.22 (0.19) | ❌ | — | §8.1 missing. §8.5 is about **non-University** devices, so it does not answer the question. Ranks 3–4 only share the word "University" (noise) |
| TC04 | What rules must my University password follow? | S2 §2.1 (+ items: 10 characters, 3 of 5 categories, no names), S1 §2.10, S2 §2.7, §2.9 | S2 §2.3 (0.42), §2.10 (0.40), §2.7 (0.27), §1.3 (0.25) | ⚠️ partial | §2.7 at 3 | None of the §2.1 chunks (core rules) and not S1 §2.10. All 4 chunks match lowercase `password` + `must` / `University`, same pattern as TC01 |
| TC08 | Which University systems require MFA? | S2 §2.10 (MFA for certain systems, list on the Intranet) | **S2 §2.10 (0.35)**, S1 §2 intro (0.24), S1 §3.4 (0.24), S1 §7.2 (0.12) | ✅ | 1 | Retrieval worked. Ranks 2–4 match only `University` / `systems` (noise) |
| TC09 | What types of personal devices are allowed under the BYOD policy? | S1 §2.15 ("permitted to use their own personal devices… within the terms of the Bring Your Own Device Policy (BYOD)") | S1 §2 intro (0.43), §11 (0.09), §1.1 (0.09), S2 §1.2 (0.08) | ❌ | — | §2.15 contains "personal devices" **and** "BYOD", yet was not retrieved. Ranks 2–4 score < 0.1 (pure noise) |
| TC06 | As a student, how often do I need to change my password? | S2 §2.4 ("**Change** your password… Passwords for **students** expire after 12 months") | S2 §2.9 (0.21), §2.2 (0.20), §2.6 (0.20), §1.5 (0.20) | ❌ | — | §2.4 has the same words in a different form: `student` vs `students` (no stemming) and `change` vs `Change` (case). All 4 retrieved chunks match only `password` / `change`, with near-equal scores |
| TC10 | Can I use ChatGPT to summarise a University report? | S1 §3.4 (external generative AI / public AI chatbots not permitted), §3.1, §3.5 | S1 §8.5 (0.31), **§3.4 (0.31)**, §1.2 (0.31), §2.18 (0.29) | ✅ (fragile) | 2 (3-way tie) | "ChatGPT" is not in the documents. §3.4 matched only generic words (`use`, `University`) and tied with two unrelated chunks, so it was retrieved by chance, not by meaning. §3.1 / §3.5 not retrieved |
| TC11 | Can I set up my own Wi-Fi router in my office? | S1 §2.24.13 ("Establish or operate wireless access points within University premises") | **none** (`"result": []`) | ❌ | — | Zero keyword overlap: "Wi-Fi router" vs "wireless access points", "office" vs "premises". The LLM received an empty context |

## Summary of Round 1 retrieval

| Result | Tests |
|---|---|
| Answer chunk retrieved at rank 1 | TC01-b (capital P only), TC08 |
| Answer chunk retrieved by chance (tie on generic words) | TC10 |
| Partial (some relevant chunks, core clause missing) | TC04 |
| Answer chunk **not** retrieved | TC01, TC02, TC06, TC09, TC11 |

### Why keyword retrieval failed: 6 causes, each with evidence
| # | Cause | Evidence |
|---|---|---|
| R1 | **Case-sensitive matching** | TC01: `password` → not retrieved, `Password` → rank 1. TC06: `change` vs `Change` |
| R2 | **No stemming** (singular ≠ plural) | TC06: `student` vs `students` |
| R3 | **Synonyms / different wording** | TC11: "Wi-Fi router" vs "wireless access points" → 0 chunks. TC10: "ChatGPT" vs "public AI chatbots" |
| R4 | **Generic words dominate scores** (`must`, `use`, `University`, `password`) | TC01, TC04, TC10: many chunks tie on the same score; ties are ordered arbitrarily |
| R5 | **Only 10 keywords per chunk, partly used by the prefix** (`Policy`, `Section`, `item`, clause number) | Chunk-08: 5 of 9 keywords come from the prefix. TC09: §2.15 contains "personal devices" and "BYOD" but was not retrieved |
| R6 | **Language mismatch** | TC12: Arabic question vs English documents |
