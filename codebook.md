# Codebook v7.12: What kind of AI mention is it?

Label only the AI parts of each Beige Book paragraph. Give every label that applies, separated by `;`.

## Labels

| Label | Use when the AI part says… | Example |
|---|---|---|
| `replacement` | Firms **are** cutting staff, not hiring or reducing headcount because of AI, including when AI efficiency led to fewer workers | "Demand for marketing professionals has waned, partly due to efficiencies brought about by AI." |
| `productivity` | Firms **are using AI to do tasks** or work more efficiently (more output, cost savings, specific use cases), with no reduction in workers mentioned | "Firms are using AI for note-taking, data analysis and proofing documents." |
| `investment` | Firms or investors are **choosing to put money into** AI: buying AI tools, building data centers, or funding AI companies (e.g. venture capital), with no effect on workers mentioned | "Venture capital dealmaking was reportedly strong for GenAI-focused companies." |
| `prices` | AI is **raising costs or prices**: AI/software costs are high or rising, or AI demand is pushing up costs of electricity, chips or IT. Means prices of goods and services, **not** what investors pay for companies or stocks (that's `investment`) | "Elevated costs for technology such as software and AI continued to impact banking contacts." |
| `ai_boom_demand` | The AI industry's growth, **or customers' adoption of AI**, is **creating demand in another industry** (real estate, construction, energy, hiring, professional services) | "Demand was robust among AI-related firms seeking space." |
| `skills` | Changes in **demand for skills**: hiring or paying more for AI-skilled workers, a shortage of AI skills, training or retraining | "Workers with AI skills remained highly sought after." |
| `limited_effect` | AI is **already in use or present**, and firms report it has had **little or no effect so far** (on employment, output or anything else). **Not** for effects that haven't happened because the AI change itself is still expected (that's `sentiment`) | "Contacts said AI had not yet meaningfully affected hiring." |
| `sentiment` | **Expectations, worries or plans**, with no action yet | "Contacts expect AI to reduce staffing needs next year." |
| `other` | Fits none of the above. **Always add a note.** | |

## Rules for deciding

1. **Happened or expected?** If it's only expected, use `sentiment`. If it happened, use one of the other labels.
   - "AI hasn't changed our hiring" → `limited_effect`
   - "We don't expect AI to change our hiring" → `sentiment`
   - "Firms are using AI to improve efficiency" → `productivity`; "Firms plan to use AI…" → `sentiment`
2. **Give every label that applies** to the AI parts, separated by `;` (e.g. `skills;replacement`). Ignore the non-AI parts of the paragraph.
3. **Unsure whether a label applies?** Write it in the notes as "unsure: …".
4. **Spending *on* AI → `investment`. Spending *by* AI companies, or AI's growth creating demand in another industry → `ai_boom_demand`.** If unsure, ask whose story the paragraph tells: the one spending on AI, or the business receiving the demand.
5. **Label only what the text states.** If a detail isn't written (what the space is for, why firms acted, whether AI caused a change), don't infer it.
6. **AI efficiency that led to fewer workers or less hiring → `replacement`.** Use `productivity` only when gains are described without a reduction in workers.
7. **Tasks aren't jobs.** AI doing tasks that people used to do → `productivity`, unless the text says workers were cut or hiring fell (then `replacement`, rule 6).
8. **Money going to AI:** chosen spending → `investment`; a cost pressure or rising price → `prices`; cost *savings* from AI → `productivity`.
9. **Data centers count as AI-related**, even when the sentence doesn't say "AI", **and add the note "data center"** when a label rests only on a data-center sentence. (A judgment call: data centers also serve ordinary cloud computing. The note lets us run the analysis with and without data centers, as a robustness check.)
10. **"AI-related demand" means customers buying because of AI** (chips, equipment, freight, energy, office space), not a firm using AI. A firm *selling to* the AI industry → `ai_boom_demand`. A firm *using* AI → `productivity`.
11. **Vague summary sentences** ("AI was a growing challenge") get no label of their own when later sentences give the specifics. If the vague sentence is the only AI part, use `other` with a note.

12. **For `sentiment`, write what the expectation is about in the notes**: "about: skills", "about: replacement", "about: prices", etc. Topic labels (`skills`, `replacement`…) count only things that have happened.

13. **Gains described as small, incremental or minor → `limited_effect` only, not `productivity`**, so a weak result isn't counted as both.

14. **When AI demand raises prices, use both `ai_boom_demand` (the demand) and `prices` (the price effect).** They are two steps in one chain; recording only one loses half of it.

15. **`sentiment` covers worries, perceptions and expectations from anyone** (firms, workers or other contacts) when no action is described.

16. **Exploring vs piloting.** *Exploring*, *considering* or *evaluating* AI → `sentiment` (a plan, not yet in use). *Piloting*, *testing* or *rolling out* AI → the action label that fits (usually `productivity`), because the AI is in use, even on a small scale.

## Worked examples

| Paragraph (AI part) | Label | Why |
|---|---|---|
| "Demand was robust among AI-related firms seeking space." | `ai_boom_demand` | Spending *by* AI firms (rule 4) |
| "AI skills sought after… marketing demand waned, partly due to AI efficiencies." | `skills;replacement` | Two separate effects (rule 2); efficiency led to fewer workers (rule 6) |
| "Impacts of AI on employment, including limited effects, retraining…, and hiring less because of AI." | `limited_effect;skills;replacement` | Three effects listed (rule 2) |
| "AI used for HR tasks, research, analyzing data, taking notes, proofing documents." | `productivity` | Tasks, not jobs (rule 7) |
| "Elevated costs for technology such as software and AI continued to impact banking contacts." | `prices` | A cost pressure, not chosen spending (rule 8) |
| "Venture capital dealmaking was reportedly strong for GenAI-focused companies." | `investment` | Money flows *into* AI companies (rule 4) |
| "Companies selling AI-related technologies were acquired for prices at significant multiples of their revenues." | `investment` (note: "high AI valuations") | Buying AI companies is money *into* AI (rule 4); the price of a company is an asset price, not `prices` |
| "Customers adopting AI tools…reduced the demand for their consulting services. A law firm reported an uptick in business…from data center and energy projects." | `ai_boom_demand;other` (note: "AI reducing demand for services") | Two opposite effects (rule 2); data centers count as AI (rule 9); the opening "AI challenges" line is covered by the specifics (rule 11) |

## Watch list (use the closest label + a note for now)

| Possible new label | Note to write | Why it matters |
|---|---|---|
| `valuations` | "high AI valuations" | The Fed watches asset valuations for financial-stability risks (bubbles) |
| `disruption` | "AI reducing demand for services" | The reverse of `ai_boom_demand`: customers using AI instead of paying a firm. An employment risk in services |

## How the labels map to the Fed's goals

| Fed goal | Labels |
|---|---|
| Employment | `replacement`, `skills`, `limited_effect`, `ai_boom_demand` |
| Prices / inflation | `prices` (and `productivity`, which eases price pressure) |
| Growth / adoption | `investment`, `productivity` |

## Change log

- **v1 → v2:** added `other` (with notes); widened `skills` to cover hiring/paying for AI skills; added rules 1–3 and the watch list.
- **v2 → v3:** added `limited_effect` (little or no AI effect observed so far).
- **v3 → v4:** added rule 4 (spending *on* AI vs. *by* AI firms) and rule 5 (label only what's stated). Promoted `ai_boom_demand` to a full label (it absorbs the earlier `job_creation` idea).
- **v4 → v5:** allowed multiple labels per paragraph (rule 2); rule 3 now covers uncertainty; added rule 6 (efficiency leading to fewer workers → `replacement`).
- **v5 → v6:** widened `productivity` to include AI use cases and task automation; added rule 7 (tasks aren't jobs).
- **v6 → v7:** promoted `prices` to a full label (watch list now empty); added rule 8 (`investment` vs `prices` vs savings).
- **v7 → v7.1:** widened `investment` to include investors funding AI companies (e.g. venture capital).
- **v7.1 → v7.2:** clarified that `prices` means goods/services prices, not asset prices; added `valuations` to the watch list.
- **v7.2 → v7.3:** added rule 9 (data centers count as AI) and rule 10 (vague summary sentences); added `disruption` to the watch list.
- **v7.3 → v7.4:** added rule 10 ("AI-related demand" means customers buying because of AI); old rule 10 is now rule 11. Added after the label review (Pattern A).
- **v7.4 → v7.5:** added rule 12 (`sentiment` gets an "about: …" note; topic labels count only things that happened). Added after the label review (Pattern C).
- **v7.5 → v7.6:** rule 9 now requires a "data center" note when a label rests only on a data-center sentence, so results can be checked with and without them (robustness check). Added after the label review (Pattern E).
- **v7.6 → v7.7:** widened `ai_boom_demand` to include demand created by customers' AI adoption (the mirror of `disruption`). Added after the label review (row 9).
- **v7.7 → v7.8:** added rule 13 (small gains → `limited_effect` only). Added after comparing Claude's labels with the hand labels (row 11), so the 85% score was measured on v7.7.
- **v7.8 → v7.9:** added rule 14 (AI demand that raises prices gets both `ai_boom_demand` and `prices`). Added after comparing Claude's labels with the hand labels (row 33).
- **v7.9 → v7.10:** added rule 15 (`sentiment` includes workers' and other contacts' views, not only firms'). Added after comparing Claude's labels with the hand labels (row 31).
- **v7.10 → v7.11:** tightened `limited_effect` to cases where AI is already present; effects still waiting on expected AI changes are `sentiment`. Added after comparing Claude's labels with the hand labels (row 4).
- **v7.11 → v7.12:** added rule 16 (exploring/considering AI → `sentiment`; piloting/testing/rolling out → an action label). Added after the blind re-test on 30 fresh paragraphs (60% exact, sentiment κ = 0.29), where half the disagreements turned on this line. The 60% was measured on v7.11.
