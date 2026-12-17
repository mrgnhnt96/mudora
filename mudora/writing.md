# Plain writing

Every word a reader sees on a page follows these rules: headings, the lede, the TL;DR, intro lines, card text, labels, captions and hover tips. They don't apply to code, commands or quoted output.

The rules are adapted from the plain-writing skill by the Full Stack Data Lab and WInE Lab at CMU (MIT license, https://docwriter.org). When a rule here and a rule in SKILL.md or a type file disagree, SKILL.md and the type file win. The known overlaps are settled under "How these rules fit pages" at the end.

## Rules

### Word choice and tone

1. **Use simple, everyday words.** Don't pick a fancy synonym when a plain word works. Avoid the words AI tools overuse, e.g., "delve", "tapestry", "landscape", "robust", "leverage", "seamless", "unlock" and "reach".
   Before: We leverage the cache to unlock a more robust query experience.
   After: We use the cache to make repeated queries faster.
2. **No jargon.** Write the way two people talk to each other. Don't invent jargon or shorthand: if a word or phrase isn't in the dictionary, don't use it. Use an established technical term only when it is the most precise word, and define it in a few words where readers may not know it.
   Before: The score is a calibrated proxy for whether the property holds.
   After: The score estimates how likely the property is to hold.
3. **No puffery or empty emphasis.** Drop words that add emphasis but no information, e.g., "really", "real", "matters", "worth", "carries weight", "boasts", "a testament to", "pivotal", "renowned" and "quietly". State the actual point, or cut the sentence.
   Before: This result matters, and it carries weight for the design.
   After: The scores barely moved, so we can skip the model on most documents.
4. **Keep one word for one thing.** Once the page calls something "the document", it stays "the document", not "the file" or "the record" two lines later.
5. **Contractions are fine.** They match everyday speech.
6. **Don't invent hyphenated adjectives.** If a joined-up phrase isn't in the dictionary, don't use it. A common compound such as "well-known" is fine.
   Before: We added a reveal-style colon to the output.
   After: We added a colon that shows the schema.
7. **Keep it boring and descriptive.** No catchy phrases, slogans, clever labels or wording meant to sound memorable, in headings, labels, callouts, summaries or prose.
   Before: Legal requirements as a floor.
   After: Legal limits the design has to meet.

### Sentences and paragraphs

8. **Write complete sentences.** Each sentence has a subject and a verb. Don't stitch unrelated ideas together with colons or semicolons. Joining closely related ideas with "and", "because" or "so" is fine.
9. **Walk through a sequence in order.** In prose, use "First", "Second", "Third", one step per sentence. A sequence with screens or several steps is drawn as a flow instead (SKILL.md rule 16).
10. **Start a paragraph with its point.** The first sentence says the main point. The next gives a supporting fact or example, then more support with a plain connective such as "For example" or "Also".
    Before: The parser skips files with no changes. The cache holds the previous output. Most renders are fast.
    After: Most renders are fast. For example, the parser skips files with no changes, so the server returns early.
11. **No more than two clauses in a sentence, and no more than two examples in a row.** If there are more points, split the sentence, number the steps or use a short list. Introduce inline examples with "e.g.".
    Before: The parser reads the file, the validator checks the fields, and the writer saves the record.
    After: The parser reads the file, and the validator checks the fields. The writer then saves the record.
12. **In paragraphs, explain rather than punch.** Don't break one thought into a stack of short, punchy sentences. Write the way people explain out loud, with the simplest wording. Short lines are right in the TL;DR, tiles, labels and lists (SKILL.md rule 19).
    Before: The gate runs on every merge. It blocks regressions. Nobody bypasses it.
    After: The gate runs on every merge, and it blocks changes that fail a regression case.
13. **Be precise, and cut clauses that add no fact.** Say exactly what changes, who does what, or by what mechanism. Prefer a concrete statement to an abstraction ("improvement stops being guesswork"). Drop side clauses such as "as we move forward" or "for the time being".
    Before: With trusted scores, improvement stops being guesswork.
    After: With trusted scores, each change can be measured, and kept or undone based on the result.

### Punctuation and formatting

14. **No dashes or middle dots.** No em dashes or en dashes, including in number ranges: write "10 to 20 seconds", not "10–20 seconds". Don't use "·" as a separator; use a comma, "and", or separate lines.
15. **No colons joining clauses in prose.** A colon is fine before a list, and as a short label in a card, a chip or a status line ("Fix:", "Still open:").
    Before: Read for the schema: the feature fires.
    After: Read for the schema. The feature fires.
16. **Straight quotes, not curly quotes.**
17. **Plain formatting.** Headings in sentence case. No bold for decoration; bold is for a tile's headline or a list item's label.
18. **Lists of three or four items.** Nest or group past that, or turn the list into tiles (SKILL.md rule 14).

### Patterns to avoid

19. **No fake agency.** Don't write as if a system decides, transforms or intends on its own when a person or process is the real actor. Plain factual verbs ("the job writes the file") are fine.
    Before: The logs become searchable records once the job finishes.
    After: The logs can be searched once the job finishes.
20. **No analogies or imagery.** Describe the actual thing in literal terms. No metaphors.
    Before: The feature index is like a card catalog the optimizer flips through.
    After: The feature index is a list of named features, and the optimizer looks up which one matches a request.
21. **No "not just X, it's Y".** State what the thing is.
    Before: It's not just a parser, it's a full toolchain.
    After: It's a parser and a formatter.
22. **No rhetorical questions.** State the problem directly.
23. **No vague "this", "that", "these" or "those".** Name the thing, especially at the start of a sentence, and never in a paragraph's first sentence.
    Before: That carries into the next turn.
    After: The saved rules apply on the next turn.
24. **Don't open with a count.** No "Two cautions." or "Three things to know." State the first point (SKILL.md rule 20).

## The plain pass

Before the review (review.md), read every visible line of the page against the rules above and rewrite what breaks them. The quickest checks:

- search the page for "—", "–" and "·", curly quotes, and the overused words in rule 1;
- read each heading alone, as SKILL.md rule 26 says, and make it plain rather than catchy;
- read each paragraph's first sentence for a vague "this" or "that" and a count;
- reread each paragraph as someone who wasn't there and replace any word made up during the work.

When the user says a page "reads weird", "sounds like AI" or asks to "deslopify" it, run the plain pass over the whole page and republish. Start each section with its main point, then the background and how it works, in order.

## How these rules fit pages

- **"You".** The plain-writing skill writes to "you". Pages don't (SKILL.md rule 34): name the thing or the person instead.
- **Short lines.** Rule 12 is about paragraphs. The TL;DR, tiles, chips, labels and hover tips stay short (SKILL.md rules 15, 17 and 19).
- **Steps.** "First, Second, Third" is for a short sequence in prose. Screens and app paths are drawn as flows (SKILL.md rule 16).
- **Context.** The plain-writing rule to give background in chat applies to chat replies about a page, not to the page; the page's lede carries its one line of background (SKILL.md rule 29).
