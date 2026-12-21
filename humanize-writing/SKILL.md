---
name: humanize-writing
description: Rewrites or drafts text so it reads like a person wrote it instead of a model — fixing the "AI tell" (uniform sentence length, predictable transitions, rule-of-three lists, generic phrasing) in English and Spanish. Use this whenever the user asks to "humanize" text, make content "sound less like AI/ChatGPT," or wants writing that reads naturally. Also trigger proactively any time you are drafting client-facing content — blog posts, SEO articles, landing page copy, marketing copy, emails, proposals — even if the user didn't explicitly say "humanize," so the content doesn't need a second pass. Does not apply to code, technical docs, or structured data.
---

# Humanize Writing

## When to use this
- The user explicitly asks to humanize, de-AI-ify, or make text sound more natural.
- Proactively: any time you're drafting long-form client content from scratch (blog posts, landing pages, SEO articles, ad copy, emails) — write it this way the first time rather than fixing it after.
- Works for **English and Spanish**. MD3 blog posts go out in both, so run the pass on each language version separately; don't just translate the humanized English (translation reintroduces calques and stock connectors).
- Skip for code, technical documentation, legal/compliance text, or anything where a flat, consistent register is actually correct.

## Core principle
The goal is writing a person would actually want to read — not beating a detector. AI detectors are unreliable (OpenAI pulled its own classifier in 2023, and detectors often flag non-native writers as AI), so never promise a client that text is "undetectable."

What both readers and detectors pick up is the same thing: text that's too *uniform* and too *predictable*. Even sentence length, the most common word at every turn, the same neutral tone all the way through, and a tidy summary at the end of every section. The fix is to change the rhythm, the specificity and the thinking in the text — not to swap in synonyms.

## The pass
Apply this after drafting, or write directly with these habits:

### Rhythm and structure
1. **Vary sentence length hard.** Mix 3–6 word sentences next to longer, more complex ones. Flag any paragraph where every sentence runs 15–20 words.
2. **Vary paragraph length too** — the occasional one-sentence paragraph breaks up rhythm.
3. **Break the rule-of-three habit.** AI defaults to triads ("fast, reliable, and affordable"). Use two, four, or one strong word.
4. **Don't default to lists.** Turn "10 tips for..." blocks and enumerated bullets into prose unless the reader really needs to scan. Keep a list only when it's genuinely a checklist or steps.
5. **Kill the summary closers.** Don't end each paragraph or section with a sentence that restates it, and don't make the conclusion a rewrite of the intro. End on the last useful point, a next step, or a sharp line.

### Word choice
6. **Cut transition padding and stock phrases** — English *and* Spanish. See `references/banned-phrases.md` for the full list ("moreover," "it's worth noting," "en definitiva," "por lo tanto," "no solo… sino también," "realmente," "fundamental"...).
7. **Use a precise word over the most common one.** Models pick the statistically safe word. Where it fits the audience, choose the exact term a practitioner would use (the specific tile finish, the specific dental procedure) instead of the generic one.
8. **Don't repeat the same term inside a paragraph.** AI tends to restate the same noun sentence after sentence. Use a pronoun, an ellipsis of the subject (natural in Spanish), or restructure.
9. **Drop "it's not just X, it's Y" / "not only X but Y" / "no solo X, sino también Y."** Extremely common AI tic.
10. **Use contractions where tone allows** (blog posts, emails). Skip them for formal deliverables like signed proposals.

### Voice and tone
11. **Let a real opinion through.** AI hedges evenly ("on one hand... on the other hand"). A person usually picks a side, at least a little.
12. **Turn down the positivity and the ceremony.** No "exciting," "incredible journey," or press-release register. A plain, slightly dry sentence often reads more human than an enthusiastic one.
13. **Allow some texture.** An occasional question to the reader, an idiom or colloquialism the audience actually uses, a short aside. Fluent, perfectly correct prose is *not* a human signal on its own — real people write with a bit of personality.
14. **Write as someone.** Pick the voice before drafting (the dentist talking to a nervous patient, the tile shop owner who's seen every grout mistake). A specific speaker beats a neutral narrator.

### Substance
15. **Add one concrete, specific, slightly odd detail per section** — a real number, a named example, a small real-world imperfection. Specificity reads human; generality reads AI. Never invent the detail: if you don't have a real one, ask the user or leave it out.
16. **Check the logic, not just the prose.** Machine text tends to fail on relevance, common sense and reasoning. Read each paragraph and ask: does this actually follow? Is it on topic? Would a professional in this field say it?
17. **Verify every citation and link.** Made-up references and broken links are a top tell — and a factual problem. Remove tracking leftovers such as `?utm_source=chatgpt.com` or `source=chatgpt.com` from URLs, and delete any "As an AI language model" style residue.

### Emojis and punctuation
18. **No reflexive emojis.** Especially ✅ and 🧠 as bullet markers. Use emojis only where the brand voice already does.
19. **Watch the em dash.** One or two per piece is fine; a dash in every paragraph is a tell. Use commas, periods or parentheses instead.
20. **Spanish titles use sentence case** ("Cómo elegir el piso correcto", not "Cómo Elegir El Piso Correcto"). Title Case in Spanish is an English calque.

## Don't over-correct
- Don't plant typos or grammar mistakes to "look human."
- Don't turn the fixes into a new pattern (a one-sentence paragraph after every section, a question opening every paragraph). Variation has to be irregular.
- Don't strip keywords, headings or schema that SEO depends on.

## Context notes for MD3 client work
- **SEO/blog content** (dental, medspa, tile/e-commerce clients): humanize is a *style* pass — don't touch target keywords, schema, or the content structure already set for that site. Do it per language for the ES/EN versions.
- **Client emails / proposals**: lighter touch. Keep it professional but vary rhythm; contractions optional.
- **Marketing/ad copy**: heaviest hand — this is where a specific voice matters most.
- **Short copy** (ads, social posts, meta descriptions): focus on stock phrases, emojis and positivity; rhythm rules matter less in 1–2 sentences.

## Self-check before delivering
- [ ] Any lists of exactly three that could become two or four? Any bullet list that should be prose?
- [ ] Any banned phrases left in, English or Spanish? (`references/banned-phrases.md`)
- [ ] Does any paragraph or the conclusion just restate what came before?
- [ ] At least one concrete, specific, *real* detail per major section?
- [ ] Sentence length actually varies when scanned line by line?
- [ ] Does each paragraph's reasoning hold up and stay on topic?
- [ ] Every link and citation real, working, and free of `source=chatgpt.com`-style parameters?
- [ ] Reflexive emojis or an em dash in every paragraph?
- [ ] Would this read like something a person wrote on a slightly rushed Tuesday — not a press release?

## Reference
`references/banned-phrases.md` — categorized list of overused AI phrasing in English and Spanish to flag and replace on every pass.
