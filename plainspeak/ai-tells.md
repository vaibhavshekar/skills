# AI Writing Tells - Full Catalogue

Deep-reference companion to `SKILL.md`.
Source and further reading: [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
Use `SKILL.md` for the method; use this file when you want the complete list of flagged patterns and the reasoning behind each.

A note on how to read this: a single instance of any item below is usually fine - real people write "is a testament to" sometimes.
The tell is the **cluster**. When several of these co-occur in one passage, it reads as machine-generated. Edit for the pattern, not the isolated word.

---

## 1. Content patterns

### Significance and legacy inflation
Generic claims of broad importance that could be pasted onto almost any subject.

Watch for: stands as, serves as, is a testament to, played a vital / significant / crucial / pivotal role, underscores its importance, reflects a broader, symbolizing, setting the stage for, marking, shaping, represents a shift, key turning point, evolving / ever-evolving landscape, focal point, left an indelible mark, deeply rooted.

Fix: state the fact plainly, or cut the claim. "X was founded in 1989" - not "X's founding in 1989 marked a pivotal moment in the evolution of the field."

### Canned notability / attribution emphasis
Over-justifying why the subject matters by naming source *types*.

Watch for: independent coverage, local / regional / national media outlets, trade publications, profiled in, written by a leading expert, active social media presence.

### Superficial analysis dressed as depth
Trailing present-participle clauses that assert significance without adding information.

Watch for: highlighting, underscoring, emphasizing, ensuring, reflecting, symbolizing, contributing to, cultivating, fostering, encompassing, enhancing; plus "valuable insights", "align / resonate with", "has generated debate about".

Fix: delete the `-ing` tail. "The API caches responses, enhancing performance" → "The API caches responses."

### Promotional / travel-brochure tone
Watch for: boasts, vibrant, rich, profound, nestled, in the heart of, natural beauty, groundbreaking, renowned, diverse array, showcasing, exemplifies, commitment to, seamless.

### Vague / weasel attribution
Implying consensus that one or two sources don't support.

Watch for: industry reports, observers have cited, experts argue, some critics argue, studies show, several sources / publications, "such as" before a padded list.

Fix: name the actual source, or drop the claim.

### Formulaic Challenges / Future sections
The rigid arc: positives → manufactured challenges → vague hopeful resolution.

Watch for: "Despite its X, it faces several challenges", "Despite these challenges", headings like "Challenges and Legacy", "Future Outlook", "Looking Ahead".

Fix: delete the section unless it contains real, sourced, specific content. This is one of the strongest structural tells and the easiest to miss when you only edit at the word level.

---

## 2. Language and grammar

### The vocabulary cluster
High-frequency AI words. Density is the signal.

Common across eras: additionally, boasts, bolster / bolstered, crucial, delve, emphasizing, enduring, foster / fostering, garner, highlight / highlighting, intricate / intricacies, interplay, landscape, leverage, meticulous / meticulously, pivotal, showcasing, tapestry, testament, underscore, valuable, vibrant.

Fix: plain equivalents. delve → look at; leverage → use; garner → get / receive; foster → encourage; utilize → use; meticulous → careful.

### Avoiding plain copulatives
Replacing "is / are" with elaborate stand-ins.

Watch for: serves as, stands as, marks, represents, embodies, boasts, features, offers, maintains, refers to.

Fix: "is", "are", "has". "The library serves as a tool for X" → "The library is a tool for X."

### Negative parallelism
Reads as retroactively correcting a misconception no one raised.

Patterns: "Not only X, but also Y" / "It's not X, it's Y" / "X, rather than Y" / "no…, no…, just…".

Fix: one direct positive statement.

### Rule of three
Adjective-adjective-adjective, or three parallel short phrases, used to fake comprehensiveness.

Watch for: "fast, reliable, and scalable"; "short phrase, short phrase, and short phrase".

Fix: keep the true items, cut the padding. Three is fine when all three are real and load-bearing.

### Forced lexical variation (elegant variation)
Systematically never repeating a noun, reaching for awkward synonyms to avoid it. Real writing repeats key terms.

---

## 2b. Voice and rhythm
These come from the [stop-slop](https://github.com/hardikpandya/stop-slop) taxonomy and catch tells that word-swaps miss. They matter most in essays, blog posts, and narrative prose.

### False agency
Inanimate subjects performing human actions: "the decision emerges", "the code tells a story", "the results speak to a broader truth".
Fix: name the human actor, or state the plain fact. "We chose X" not "the choice of X emerges."

### Dramatic fragmentation
Choppy sentence fragments deployed for effect. Like this. For emphasis.
Fix: rejoin into normal sentences. A rare fragment is fine; a habit of them is the tell.

### Rhythm monotony
Every sentence roughly the same length, every paragraph landing on a short punchy closer. Reads hypnotic and machine-even.
Fix: vary sentence length deliberately - some long, some short.

### Throat-clearing openers
Sentences that delay the point: "It's important to note that", "At its core", "In today's fast-paced world", "When it comes to".
Fix: delete the opener; start with the actual claim.

### Meta-commentary / narrator-from-a-distance
Self-referential asides about the text itself, or an impersonal removed voice: "In this section we'll explore", "The rest of this piece argues", "One might consider".
Fix: cut the scaffolding and say the thing directly.

### Pull-quote phrasing
Lines engineered to sound quotable rather than to communicate: aphoristic, over-balanced, slightly hollow.
Fix: prefer the plain version that actually informs.

### Emphasis crutches and adverbs
Intensifiers propping up weak claims: very, truly, incredibly, remarkably, deeply, fundamentally.
Fix: delete most of them; if the claim needs "very" to land, strengthen the claim instead.

---

## 3. Style and formatting

- **Title Case In Every Heading** → sentence case.
- **Over-bolding** of phrases and "key takeaways" → bold only where genuinely needed.
- **Bold-header bullet lists**: bullet → **Bold label:** → description, repeated for every item → convert to prose or plain bullets when the labels aren't real terms.
- **Em-dash overuse** → restructure; keep at most where a human naturally would.
- **Emoji as list markers or section dividers** → remove.
- **Tables for non-tabular data** → prose or lists.
- **Curly quotes and apostrophes** `"" ''` → straight `" '`.
- **Skipped heading levels** (H2 → H4) → fix hierarchy.
- **Thematic breaks (`---`) before headings** → remove.

---

## 4. Chat / assistant leakage
Delete outright - these should never survive into a document.

Watch for: "Certainly!", "Of course!", "Sure!", "I hope this helps", "Let me know if you'd like…", "As an AI language model", "I can't browse the internet", "As of my last knowledge update", "Here's the rewritten version:", "In conclusion,", "Overall,".

---

## 5. Filler transitions
Openers that pad without connecting ideas.

Watch for: Moreover, Furthermore, Additionally, Notably, Importantly, Significantly, In conclusion, Overall, Ultimately, "It's worth noting that", "It is important to note that", "In today's world", "In the modern era".

Fix: usually deletable. If a real logical link exists, use a plain one (so, but, and, because).

---

## 6. Markup and citation tells (for wiki/reference work)
Mostly relevant when editing sourced articles rather than prose, but worth knowing.

- Markdown (`**bold**`) where wikitext is expected (`'''bold'''`).
- Leftover model artifacts in text: `turn0search0`, `contentReference`, `oaicite`, `:::writing`, `grok_card`.
- Broken external links, invalid DOIs/ISBNs, DOIs pointing to unrelated papers.
- Book citations with no page numbers; `utm_source=` tracking params left in URLs.
- Named references declared but never cited.

---

## 7. What is NOT a reliable tell (avoid false positives)
The article is explicit that detection is hard. Do not treat these as proof of AI, and do not "fix" text just to dodge them:

- **AI-detector tools** are unreliable; humans distinguish AI text no better than chance in studies. Don't trust a score.
- **A single em dash, a single "testament to", one "not X but Y"** - humans write these. Only the cluster is diagnostic.
- **Clean grammar and clear structure** are not tells. Good human writing is also clean.
- **Human writing is drifting toward LLM phrasing** anyway, so overlap is expected.

The takeaway for humanizing: edit for the density of tells and the fabrication risk, not for a checklist you apply blindly. The goal is text that reads plainly and truthfully, not text engineered to beat a detector.
