# Humanizer Pro — Reference Catalog (English)

Consult this file for the 29 AI-writing patterns, the syntax diversity matrix for burstiness and `zero-expansion` mode, and the 0–100 AI-ness scoring rubric.

> Patterns marked *weak alone* warrant an edit only when clustered with other signals or when matching the user's explicit audit request. A single isolated match (e.g., one *pivotal* or one em-dash) proves nothing.

---

## A. Staging Instead of Stating

### 1. Not X but Y (Negative Parallelism)
Watch for "not just X, but Y", "less X, more Y", "rather than simply", a clipped "no guessing", or a denial followed by a correction. Remove the negative half when it invents a position nobody took; keep real corrections.
- **Before:** It's not just a new key. It's a milestone. For the first time, I have a place of my own.
- **After:** This key opens the first place I've ever had to myself.
- **Keep:** We didn't lose the backups. We lost the encryption keys.

### 2. One-Line Closers & Dramatic Fragments
Cut verdicts that repeat the paragraph ("That is the real win", "Let that sink in", "This matters because...", closing "Overall" / "Ultimately"). Fold repetitive micro-sentences back into one clear action. Stop after a concrete scene instead of naming the moral.
- **Before:** I called my sister to tell her I got the job. She screamed so loudly I had to hold the phone away from my ear. That's the power of family support.
- **After:** When I called to tell my sister I got the job, she screamed so loudly I had to hold the phone away from my ear.
- **Before:** The printer jammed. Then it jammed again. And again. All in ten minutes.
- **After:** The printer jammed three times in ten minutes.

### 3. Sayings That Sound Deep
Watch for "at its core", "what really matters", "the deeper issue", "the currency of", and "the architecture of". Keep metaphors that clarify unfamiliar concepts; replace pseudo-profundity with what happened.
- **Before:** Trust is the currency of remote work. At its core, it's about keeping commitments across time zones.
- **After:** We work across time zones. I count on you to do what you promised while I'm asleep.

### 4. Staged Run-Up Before the Point
Cut routine announcements ("I'm thrilled to announce", "Let's dive in", "Here's the thing", "Honestly?", "the part worth sharing"). Name what a vague "the part" refers to.
- **Before:** Here's what you need to know. Sharing a build folder saves space. The part nobody tells you about? One checkout can run another checkout's code.
- **After:** Sharing a build folder saves space, but one checkout can run another checkout's code.

### 5. Arguing With No One
Remove invented objections ("I'm not saying", "don't get me wrong", "some might say", "a tempting approach would be"). Keep real tradeoffs the reader actually faces.
- **Before:** I'm not saying documentation doesn't matter. You could categorize the problem another way, but the issue is whether the agent can use the instruction when it acts.
- **After:** Can the agent use the instruction when it acts?
- **Keep:** Restarting the service would drop every active session, so we rotate the tokens in place.

---

## B. Rhythm by Rule

### 6. Forced Triads (Rule of Three)
Test each item for a distinct idea. Keep three real items (and their order/weight); cut padding added purely to hit a triad. Watch for repeated paragraph templates (example → imagined benefit → lesson).
- **Before:** The workshop offers connection, collaboration and community. Each person brings a draft and reads a partner's work.
- **After:** Bring a draft to the workshop. You'll swap with a partner, read what they wrote and get a reader for your own piece.

### 7. Repeated Sentence Openings
When consecutive sentences mechanically repeat the same subject, merge them or lead with the action. Preserve deliberate anaphora ("She came. She saw. She conquered.").
- **Before:** She checked the address. She checked the number on the door. She knocked.
- **After:** She checked the address against the number on the door before she knocked.

### 8. Dashes as the Universal Connector
When em-dashes repeatedly join clauses, clarify the relationship with commas, periods, parentheses, or conjunctions. Leave direct quotes, code, paths, URLs, and numeric ranges (20–25 °C, pp. 12–18) untouched. *Weak alone.*
- **Before:** The policy — announced without warning — affects thousands of workers — and it takes effect today.
- **After:** The policy, announced without warning, takes effect today and affects thousands of workers.
- **Keep:** I was going to say yes — then I saw the deposit.

### 9. Stacked Qualifiers
Collapse redundant hedges ("could potentially", "might arguably"). Preserve genuine uncertainty, scope, safety notices, and legal conditions. *Weak alone.*
- **Before:** It could potentially be argued that the survey might suggest returns are rising. We can't tell whether the policy caused it.
- **After:** The survey suggests returns may be rising. We can't tell whether the policy caused it.

### 10. Hyphenated Pairs Everywhere
Follow the writer's style guide ("a well-documented process" → "the process is well documented" when clearer). Preserve compounds that require hyphens. *Weak alone.*

### 11. Passive Voice & Missing Subjects
Name the actor when doing so clarifies responsibility. Keep passive when the actor is unknown, irrelevant, or standard for UI/methods. *Weak alone.*
- **Before:** An error was made on our end and you were charged twice. A refund was issued today.
- **After:** We charged you twice. I'm sorry about that. We refunded the extra charge today.

---

## C. Inflation & Borrowed Authority

### 12. Overused AI Words (Co-Occurrence Clusters)
Watch for **clusters** of style words (Kobak et al., 2025): *additionally, comprehensive, crucial, delve, enduring, enhancing, intricate, landscape, meaningful, pivotal, quietly, robust, showcase, tapestry, testament, underscore*. Replace empty praise with detail; keep precise technical terms or isolated single uses. *Weak alone.*
- **Before:** Additionally, the widespread adoption of pasta is an enduring testament to Italian influence on the Somali culinary landscape.
- **After:** Pasta dishes such as baasto became common in Somalia under Italian colonial rule.
- **Keep:** The key was in the lock. I turned it quietly so the dog wouldn't wake up.

### 13. Inflated Significance
Flag ordinary updates framed as milestones, sweeping trends, or dramatized imaginary scenes. Keep real plans, awards, outcomes, and the writer's own lived detail.
- **Before:** Exporting a 2 GB file used to take 14 minutes. Now it takes 11. That's the kind of improvement that changes how teams think about work. You feel it on a Tuesday afternoon when someone's waiting for a file.
- **After:** Exporting a 2 GB file now takes 11 minutes, down from 14.
- **Keep:** On Tuesday I used those three minutes to ring my dad back. He was still at the post office.

### 14. Vague Connection or Association
Name the real relationship behind "associated with", "connected to", or "linked to" when known. Keep general wording when a study only establishes correlation.
- **Before:** I was involved in the family bakery from the age of ten, with responsibility for folding boxes.
- **After:** At ten, I folded boxes in the family bakery.

### 15. Shallow `-ing` Phrases
Check clauses starting with *highlighting, underscoring, reflecting, symbolizing, showcasing*. Keep real consequences; cut forced commentary.
- **Before:** The last bus now leaves at 11:15, accommodating workers whose shifts end at 11.
- **After:** If your shift ends at 11, you have 15 minutes to catch the last bus. It leaves at 11:15.

### 16. Sales Language
Replace *breathtaking, nestled in the heart of, groundbreaking, must-visit* with concrete facts the reader will encounter. Preserve genuine enthusiasm and calls to action in pitches.
- **Before:** Our charming guesthouse boasts an unbeatable location opposite the ferry terminal.
- **After:** When you get off the ferry, look across the street from the terminal. That's our guesthouse.

### 17. Borrowed Authority
Distinguish real citations from vague prestige ("experts say", "studies show"). Name the source and finding if present; otherwise cut the empty appeal.
- **Before:** Experts say the small print on our invoice is a major source of confusion. In our test, seven of ten people missed the due date.
- **After:** We asked ten people to read our invoice. Seven missed the due date in the small print.
- **Keep:** Her work has appeared in the Financial Times and Wired. She has more than 80,000 subscribers.

### 18. Avoiding *is*, *are*, and *has*
Use simple verbs instead of *serves as, stands as, boasts, features* when meaning is identical. Keep verbs that denote a temporary role, service, or action.
- **Before:** The gallery serves as the group's exhibition space and boasts four separate rooms.
- **After:** The gallery is the group's exhibition space. It has four rooms.

---

## D. Formatting by Rule

### 19. Bold as Decoration
Remove bolding that highlights every noun. Convert labeled bullet lists into prose when labels merely echo the line. Keep definitions, warnings, steps, and comparison labels.
- **Before:**
  - **Search:** Search now checks invoice numbers.
  - **Exports:** Exports now include refunds.
- **After:** You can now search by invoice number. Exports include refunds too.

### 20. Decorative Headings
Use functional sentence-case headings (unless publication style differs). Strip ornamental dividers and emojis decorating every section.
- **Before:** `## 🚀 All Six Options, On One Screen`
- **After:** `## How the six options compare`

### 21. Curly Quotation Marks
Follow the target format for new prose. Preserve existing direct quotations and their delimiters verbatim. *Weak alone.*

---

## E. Leftovers From Chat & Draft

### 22. Chatbot Residue
Remove assistant greetings, flattery, offers, and sign-offs ("Great question!", "You're absolutely right", "I hope this helps", "Want me to go deeper?"). Keep real requests in correspondence.
- **Before:** Great question! Here's a summary. They moved the deadline to Thursday. Let me know if you'd like a deeper dive.
- **After:** They moved the deadline to Thursday.

### 23. Knowledge-Limit Disclaimers & Guesses
Cut comments about training cutoffs or search limits. Keep genuine as-of dates or source gaps that affect interpretation; never infer motive from missing information.
- **Before:** Information about her early life is not publicly available, suggesting she prefers to maintain a low profile.
- **After:** The sources say nothing about her early life.

### 24. Heading Repeated in the First Sentence
Under a heading like "Uptime", cut "Uptime is critical." Lead with information the title doesn't give.
- **Before:** `## Uptime` → `Uptime is critical. We promise 99.9% uptime per 30-day month.`
- **After:** `## Uptime` → `We promise 99.9% uptime. In a 30-day month, that allows about 43 minutes of downtime.`

### 25. Writing About the Document Instead of Its Subject
Cut empty narration ("the table below compares", "compiled from", "was added to replace"). Keep provenance, reproducibility methods, and non-obvious conventions. *Weak alone.*

---

## F. Writing for the Wrong Reader

### 26. Re-Explaining What the Reader Knows
In replies, lead with the decision or answer. Cut shared background and accepted premises; keep evidence, constraints, and next steps.
- **Before:** As you know, we agreed that we need 99% of requests under 400 ms. The results are in. Across 41,228 requests, 99.4% finished under 400 ms. So yes, we can ship today.
- **After:** Yes, we can ship today. Across 41,228 requests, 99.4% finished under 400 ms, beating our 99% target.

---

## G. Research-Backed Structural Patterns

### 27. False Ranges
Watch for pseudo-spectrums ("From intimate gatherings to global movements", "from startups to Fortune 500 giants") that sound sweeping without defining real bounds. Replace with the actual scope or audience.
- **Before:** From solo freelancers to global enterprises, our tool transforms how teams collaborate.
- **After:** Solo freelancers and large teams both use our tool to share project drafts.

### 28. Sandwich Structure & Artificial Both-Sidesism
Break formulaic templates: generic opener → exactly three balanced points → "In conclusion" wrap-up. Cut empty hedging ("While X offers significant benefits, challenges remain") that names no specific drawback or evidence.
- **Before:** While remote work offers clear benefits, organizations still face certain challenges that require careful planning.
- **After:** Remote work cuts commute time, but teams often struggle to onboard junior hires without regular face-to-face feedback.

### 29. Over-Explicit Cohesion & Flat Punctuation
ACL/EMNLP research highlights flat discourse trees and excessive explicit transitions (*furthermore, moreover, consequently, in addition*) at every sentence boundary, paired with monotonous punctuation (even after newer models reduced em-dash abuse). Drop redundant connectors when context already carries the link; allow natural variety (parentheses, semicolons, occasional short sentences or asides) matching the genre.
- **Before:** Furthermore, the cache reduced database load. Moreover, response latency dropped by 30%. Consequently, user retention improved.
- **After:** The cache eased database load and cut response latency by 30% (enough to lift retention the following month).

---

## Syntax Diversity & Burstiness Toolbox

Adapted from *Turnitout-Humanizer* to break uniform sentence length and repetitive syntax trees:

| Transformation | Structural Action | `zero-expansion` Status |
|---|---|---|
| **Clause Split** | Break a compound/complex sentence into two distinct sentences | ✅ Keep (0 net words or −1) |
| **Sentence Fusion** | Merge adjacent choppy sentences into one tighter sentence | ⚖️ Caution (watch conjunction count) |
| **Voice Inversion** | Convert Passive ↔ Active to shift subject hierarchy | ✅ Keep (±0–2 words) |
| **Topicalization** | Move an adverbial/prepositional phrase to sentence-initial position | ✅ Keep (0 net words) |
| **Information Reordering** | Reorder clauses (e.g., lead with outcome instead of premise) | ✅ Keep (0 net words) |
| **Nominalization / Verbalization** | Shift between abstract nouns and active verbs | ✅ Keep (±1–2 words) |
| **1:1 Lexical Swap** | Replace a vague word with an exact context-matched word | ✅ Keep (0 net words) |
| **Transition Injection** | Add *However / In contrast / Furthermore* | ❌ Disable in `zero-expansion` |
| **Appositive Insertion** | Insert explanatory parenthetical clauses | ❌ Disable in `zero-expansion` |
| **Conceptual Bridging** | Add thematic bridging sentences between paragraphs | ❌ Disable in `zero-expansion` |

---

## AI-Ness Scoring Rubric (0–100) — Used in `audit` Mode

Lower score = more human. Evaluate all 5 dimensions (0–20 pts each):

| Dimension | Max | What Increases the Score |
|---|---|---|
| 1. Staging & Rhetorical Clichés | 20 | Negative parallelism, staged openers, one-line moral closers, false ranges, both-sides fluff |
| 2. Rhythm, Burstiness & Syntax | 20 | Uniform sentence lengths, repeated openings, sandwich structure, flat punctuation, over-explicit transitions |
| 3. Lexical Inflation & Co-Occurrence | 20 | Clusters of AI style words, inflated significance, vague associations, shallow `-ing` tails, sales language |
| 4. Formatting & Chat Residue | 20 | Decorative bold labels, emoji headings, chatbot greetings/closers, invisible Unicode artifacts |
| 5. Voice & Reader Fit | 20 | Generic tone ignoring audience/sample, re-explaining known context, passive evasion |

**Score Bands:** `0–15` Natural human | `16–35` Light AI trace | `36–65` Noticeable AI | `66–100` Heavy AI.

### Audit Report Template
```markdown
### AI-Ness Audit
- **Score:** `[Before]/100` → `[After]/100` (`[Band]`)
- **Word count:** `[Before]` → `[After]` (`[Mode: natural | zero-expansion]`)
- **Unicode hygiene:** `[Deleted X zero-width chars; normalized Y narrow/NBSP spaces | None found]`

### Key Fixes
- `[Pattern #]` Short explanation of change

### Suggested Concrete Details (Optional — User-Supplied Only)
- 1–2 spots where adding a real metric, date, quote, or personal example will make the prose distinctly yours.
```

---

## Sources
- [`blader/humanizer`](https://github.com/blader/humanizer) (v5.0.0, MIT License)
- [`Turnitout-Humanizer`](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer) (structural diversity, burstiness, zero-expansion controls)
- Kobak et al. (2025), *"Delving into LLM-assisted writing in biomedical publications through excess vocabulary"*, *Science Advances*
- ACL / EMNLP (2025–2026) stylometric findings on syntactic uniformity, burstiness, and discourse flatness
- Wikipedia: *Signs of AI writing* (`WP:AISIGNS`)
- Madaan et al., *Self-Refine* (adversarial critique-and-revise to mitigate self-bias)
