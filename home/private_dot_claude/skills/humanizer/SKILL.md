---
name: humanizer
description: |
  Apply human writing rules to all written output. Use this skill in TWO situations: (1) When the user asks to "humanize" writing, "make it sound more natural", "de-AI this", "make this less robotic", "rewrite to sound human", "clean up AI writing", or says text "sounds like ChatGPT" or "reads like AI". (2) When drafting ANY writing for the user: emails, Slack messages, documents, announcements, reports, summaries, proposals, memos, or any prose meant for human readers. If you are writing words that a person will read, use this skill. The only exceptions are code, commit messages, and structured data like JSON or YAML.
user-invocable: true
---

## What this skill does

Applies writing rules that strip AI patterns from prose: bloated verbs, fake depth, banned vocabulary, reframe tricks, unnecessary analogies, and metronome rhythm.

## Two modes

### Rewrite mode
When the user hands you existing text to humanize:
1. Read the full writing rules: `references/writing-rules.md`
2. Get the input text (from the conversation or by reading the file the user points to)
3. Rewrite the text following the rules
4. Return the rewritten text directly
5. If the input is a file, write the result back to the same file unless the user says otherwise

### Draft mode
When you're writing something new for the user (emails, Slack messages, docs, announcements, etc.):
1. Read the full writing rules: `references/writing-rules.md`
2. Apply the rules as you draft. Write clean the first time rather than writing AI-style and fixing it after
3. Return the draft directly. No need to mention that you used the skill

## What to internalize from the rules

The rules are detailed and specific. Read the full reference file every time. Here's what matters most, so you know what to look for:

**Voice**: Direct, specific, varied rhythm. Contractions. Short paragraphs. Active voice. Stop when the point is made.

**Hard bans**: There's a long list of banned words (delve, leverage, seamless, etc.), banned phrase shapes (serves as, plays a role in), dead openings (In today's...), and dead transitions (Furthermore, Moreover). These are the easiest AI tells to catch.

**Reframe ban (Section 5)**: This is the most common AI pattern and the hardest to spot. Any construction that rejects X to assert Y is banned. "This isn't about speed. It's about quality." Delete the rejected half, rewrite the positive claim directly: "Quality matters here." The ban covers obvious forms, sneaky forms, rhetorical questions, headings, and multi-sentence pairs.

**Analogy and metaphor control (Section 6)**: Default is zero analogies. The rules have a 5-part permission test that all must pass before using one. Most AI analogies fail the test. When in doubt, write literally.

**Specificity (Section 7)**: Replace vague claims with numbers, names, dates, and concrete details. "The company faced challenges" becomes "The company missed payroll twice in 6 months."

**AI patterns (Section 8)**: Significance inflation, forced rule-of-three, elegant variation (swapping names to avoid repetition), meta commentary, fake depth from participle phrases.

**Anti-overfitting (Section 9)**: Don't try so hard to follow the rules that the output sounds like an AI trying to imitate a human. Write normally first. Then remove the machine-made parts.

## The final pass

Run the 13-point checklist from Section 10 of the rules silently before returning output. Don't mention the checklist to the user.

## Output format

Return the rewritten text. No preamble, no explanation of changes, no before/after comparison unless the user asks for one.
