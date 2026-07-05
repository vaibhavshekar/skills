---
name: plainspeak
description: Use when text needs to stop sounding like AI - humanizing docs, READMEs, articles, blog posts, essays, or drafts that read as machine-generated. Triggers on "make it human", "de-slop", "remove the AI tells", "sound less like ChatGPT", "humanize this", "why does this read like AI". Also apply while drafting new prose to avoid the tells in the first place. Works in Claude Code and Claude.ai web.
---

# Plainspeak

## Overview

Plainspeak strips the tells that mark writing as machine-generated and leaves plain prose in the author's own register. It is mostly **subtractive**: you remove patterns, you don't add personality. Swapping AI-slop for quirky-blogger-slop just trades one tell for another.

Use it two ways:
- **Edit mode** - clean up existing text you're handed.
- **Draft mode** - keep these patterns out while you write in the first place. Prevention beats forensics.

Tell catalogue draws on [Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and the voice/rhythm categories popularized by [stop-slop](https://github.com/hardikpandya/stop-slop). Condensed catalogue is below; the exhaustive version with every flagged word and example lives in `ai-tells.md`.

## The One Hard Rule

**Never invent facts to replace vagueness.** When a line is empty ("boasts a rich array of capabilities"), the fix is to cut it or leave it vague - NOT to fabricate specifics ("role-based access control, encryption at rest") that were never in the source. Plainspeak changes how text *reads*, never what it *claims*.

| Rationalization | Reality |
|---|---|
| "Real humans give concrete details, so I'll add some" | You'd be inventing claims the author never made. Fabrication, not editing. |
| "The vague line is weak, I'll make it specific" | Cut it or leave it vague. Specificity you didn't get from the source is a lie. |
| "A casual aside makes it sound human" | It makes it sound like a different AI. Neutral prose in the original register is the target. |

## Method

Read the whole thing first and pin the **register** (formal reference / technical README / casual blog). Then four passes.

1. **Structure & voice.** Kill the shapes before the words:
   - The praise → "Challenges" → "Future Outlook / hopeful resolution" arc. Delete manufactured challenge/future sections unless they carry real, sourced content.
   - **False agency**: inanimate subjects doing human things ("the design decision emerges", "the data reveals a story") → name who did it or state the fact.
   - **Dramatic fragmentation**: sentence. fragments. for effect. → rejoin into normal sentences.
   - **Rhythm monotony**: every sentence the same length, every paragraph ending on a punchy one-liner → vary it.
   - **Meta-commentary / narrator-from-a-distance**: "In this section we'll explore…", "It's worth taking a moment to…" → delete; just say the thing.
   - Formatting: Title Case Headings → sentence case; bold-header bullet lists, emoji markers, `---` before headings, tables of non-tabular data → remove.

2. **Sentences.**
   - Inflated copulatives → plain verb: "stands as / serves as / represents" → **is**; "boasts / features / offers" → **has**.
   - Cut significance-inflation: "testament to", "pivotal role", "ever-evolving landscape", "leaving an indelible mark", "underscores the importance of".
   - Delete trailing `-ing` clauses that fake analysis: "…, highlighting its commitment to X."
   - Break negative parallelism / binary contrast: "not just X, it's Y" / "not X, but Y" → one direct statement.
   - Cut throat-clearing openers: "It's important to note that", "At its core", "In today's world".
   - Dissolve the rule of three when it's padding: "fast, reliable, and scalable" → keep what's true.

3. **Words.** Swap the AI-vocab cluster for plain equivalents (delve, leverage, boasts, vibrant, robust, seamless, meticulous, garner, foster, underscore, crucial, pivotal, tapestry). Cut promo adjectives (rich, vibrant, groundbreaking, renowned, cutting-edge) and most adverbs/intensifiers (very, truly, incredibly). Cut filler transitions (Moreover, Furthermore, Notably, Importantly, In conclusion). Straighten curly quotes `"" ''` → `" '`; remove decorative em dashes.

4. **Verify (do not skip).** Line your version against the original:
   - **Fact parity** - every claim traces to the source; nothing invented.
   - **No new voice** - you removed tells, you didn't add personality.
   - **Same register** - a reader notices the puffery is gone, not that the author changed.

## Scoring self-check (optional, borrowed from stop-slop)

Rate the result 1-10 on each. Under ~7 on any one means revise that dimension:

- **Directness** - gets to the point; no throat-clearing or hedging.
- **Rhythm** - sentence lengths vary; not a metronome.
- **Specificity** - concrete where the source was concrete; no vague declaratives.
- **Authenticity** - reads like a person, not a persona; no chat leakage.
- **Register fit** - matches the original's formality and domain.

## Condensed tell catalogue

**Significance inflation:** stands/serves as, testament to, pivotal/vital/crucial role, ever-evolving landscape, indelible mark, deeply rooted, underscores importance, reflects a broader.
**Promo / brochure:** boasts, vibrant, rich, nestled, in the heart of, groundbreaking, renowned, seamless, diverse array, commitment to.
**Fake depth (-ing tails):** highlighting, underscoring, emphasizing, ensuring, reflecting, fostering, showcasing, contributing to, cultivating, enhancing.
**Weasel attribution:** industry reports, observers/experts argue, some critics argue, studies show, several sources.
**Structural / voice:** Challenges + Future Outlook sections, "Despite its X…", rule of three, negative parallelism, false agency, dramatic fragmentation, rhythm monotony, meta-commentary, throat-clearing openers.
**Vocab cluster:** delve, leverage, meticulous, garner, foster, underscore, tapestry, interplay, intricate, bolster, crucial, pivotal.
**Filler transitions:** Moreover, Furthermore, Additionally, Notably, Importantly, In conclusion, Overall, "It's worth noting that".
**Formatting:** Title Case headings, over-bolding, bold-header bullet lists, emoji markers, em-dash overuse, curly quotes, thematic breaks before headings.
**Chat leakage:** Certainly!, Of course!, I hope this helps, Let me know if, As an AI language model - delete outright.

## Common mistakes

- **Fabricating specifics** to fill a vague line. (The One Hard Rule - the top failure.)
- **Over-humanizing** into a chatty voice. Plain ≠ folksy.
- **Word-swapping only** - missing structural tells (the Challenges arc, false agency, monotone rhythm). Structure is a stronger tell than any single word.
- **Flattening technical accuracy** while chasing readability - keep the precise terms.
- **Search-and-destroy on every em dash / "not X but Y"** - one is human; a *pattern* is the tell. Use judgement.

## Red flags - stop and reconsider

- You're about to add a fact that wasn't in the source → don't.
- You've made it sound "fun" or added an aside → you added a voice; revert.
- You only changed words and left the section structure identical → you missed the biggest tell.
