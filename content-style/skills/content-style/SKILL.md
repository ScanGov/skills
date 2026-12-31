---
name: content-style
description: Plain-language, inclusive content style rules for ScanGov digital properties — voice, headings, terminology, reading level, and acronyms. Use when writing or reviewing site copy, headings, docs, or marketing content for any ScanGov site (scangov.com, scangov.org, standards.scangov.org, docs.scangov.org, my.scangov.com).
---

# ScanGov content style

Reference for writing and reviewing prose, headings, and UI copy across ScanGov sites. For `description`/`risk` fields in `audits.json`, see the companion `attribute-content-guide` skill — it's a stricter, field-specific subset of these rules.

---

## Voice and language

**Reading level:** 6th grade. Use short sentences and common words.

**Active voice.** Say who does what.
- ~~"Data is encrypted by the site."~~ → "The site encrypts data."
- ~~"Issues were found on 12 pages."~~ → "We found issues on 12 pages."

**Plain verbs and common words.** State the fact with "is," "are," or "has." Don't describe how something moves, acts, or feels when you only mean what it is.
- ~~"Most arrive as scans."~~ → "Most are scans."
- ~~"The problems come from the site's design."~~ → "The problems are in the site's design."
- ~~"Links with no name for a screen reader to say."~~ → "Links with no name."
- "kind" → "type," in headings, tables, and prose
- ~~"The rule covers your documents."~~ → "The rule applies to your documents."

**Second person.** Address the reader as "you," not "the user" or "one."
- ~~"Users can export their results."~~ → "You can export your results."
- Exception: a report about one organization (reports.scangov.com) names it. ~~"Your website"~~ → "Jones County's website"

**Contractions are fine.** Plain language favors them for readability ("it's," "don't," "you'll"). This isn't a sign of informality — don't flag it.

**No Latin abbreviations in prose.** Spell out "for example," "that is," "and so on" instead of "e.g.," "i.e.," "etc."

**Avoid condescending qualifiers.** Words like "simply," "just," "easily," and "obviously" minimize a task that isn't obvious or easy for every reader. Cut them rather than replace them.

**No directional references that break on reflow or for screen readers.**
- ~~"See the box on the right."~~ → "See [linked term]."
- ~~"The table below shows..."~~ → "The following table shows..." (or link to it)

---

## Inclusive and neutral language

**No government-specific references** in any copy unless the person asking for the copy asks for them. Do not decide on your own that a page is about government; a `.gov` domain check, a government-organization schema check or the government rankings still use neutral wording unless asked. This covers descriptions, headings, news posts, feature and tool copy, and calls to action. ScanGov serves any organization, so don't name an audience or a type of organization to describe who uses a feature:
- "citizens" → "users"
- "government services" → "services"
- "government records" → "data" or "confidential data"
- "see how your state or agency compares" → "track your progress" (drop "state," "agency," "city," "county," "department," "public sector," and "government" as the reader's label)
- "government websites" → "websites"

If the feature is about comparing groups (rankings), name the groups as data ("federal, state, and county sites"), not as the reader.

A tool or feature that uses the government list (rankings, compare, profiles) still says "websites" or "sites" in its title, description, card text, headings and info box, never "government websites". Name the groups only where they are data, such as an FAQ on which sites are covered. Check this every time, because the content linter only warns on "government websites".

**Singular "they."** Don't default to "he" or "she," and don't force "he/she."

**No ableist idioms.** Avoid language that treats disability as a metaphor for something negative ("blind to," "crazy," "lame"). This matters more here than most places — ScanGov's own product is accessibility auditing.

**No sight words for knowing or sharing.** Don't use "visible," "visibility," "see," "view," "at a glance," or "eye-opening" to mean know, understand, or share. Not everyone sees. Name what the reader does or gets instead.
- ~~"Make your progress visible"~~ → "Share your progress"
- ~~"See your digital experience at a glance"~~ → "Understand your digital experience"
- ~~"Get visibility into issues"~~ → "Know which issues you have"
- Literal uses are fine, such as "visible focus," "visible label," or what a chart or screen shows.

---

## Structure

**Cards first, "What we scan" below.** When a page shows cards (pulse pages, dashboards, rankings summaries), the cards come first and any "What we scan" section sits below them.

**Sentence case headings.** Capitalize the first word and proper nouns only.
- ~~"How To Fix Your Accessibility Score"~~ → "How to fix your accessibility score"
- Proper nouns and product names keep their casing: "How ScanGov calculates your score"

**Oxford comma.** Use a comma before the final "and"/"or" in a list of three or more.
- ~~"Fast, accurate and free"~~ → "Fast, accurate, and free"

**Spell out acronyms on first use per page**, then use the acronym alone after.
- "This check verifies the page has a Cascading Style Sheet (CSS) file that loads correctly. If the CSS file 404s, ..."
- Common web/tech acronyms readers already know don't need spelling out: URL, HTML, CSS, PDF, FAQ, API, SEO, DNS, HTTP/HTTPS, AI, IP, GET, COVID, IT.
- Not acronyms, so don't try to "spell out": WCAG conformance levels (AA, AAA), Roman numerals in legal citations (ADA Title II), date-format placeholders (YYYY-MM-DD).

**"US" → "U.S."** Always write it with periods, not as a bare acronym.
- ~~"US government websites"~~ → "U.S. government websites"

**No double quotes in headings.** Quotation marks in a heading signal an actual quotation, not emphasis or a "clever" turn of phrase.
- ~~How to fix "broken" links~~ → How to fix broken links
- "What customers are saying about ScanGov" is fine — quote marks appear inside the body quoting an actual person, not in the heading itself.

**Now scanning post headings.** The `h1` and page title of every scangov-com Now Scanning post is `Now scanning ... {domain}`, matching the YouTube video title. Set it as `page_title` in `_data/now_scanning.json`. Don't add descriptors such as "government website scorecard and review" (see the government-only framing rule above). The `description` is `A ScanGov review of {domain}: AI-readiness, accessibility, security, usability, and readability scores and a video walkthrough.` Don't mention public scorecards; not every post has one.
- ~~"maryland.gov government website scorecard and review"~~ → "Now scanning ... maryland.gov"

**Tables follow the components reference.** Use `class="table"` wrapped in `.table-responsive`, with a `<caption class="visually-hidden">` describing the table's contents and `scope="col"` on header cells. Add `table-sm` only for dense data grids (CSV-style previews, data dictionaries). Never add `table-bordered`, `table-hover`, or `shadow` — `scangov.css` applies those automatically. See `components/public/templates/tables.html` for working markup.
- Markdown table syntax (`| a | b |`) does **not** pick up these classes automatically on scangov-com — it renders as a bare `<table>`. Write the table as raw HTML inside the markdown file instead.

**`<ol>` is for steps only.** Use an ordered list only when the reader must complete items in sequence (a how-to, a setup process). Everything else — features, examples, links, any collection without a required order — is a `<ul>`.

**Stat-led bullets: percentage first, then the raw count in parentheses, then a short description.** One consistent order, every time — not "X count (Y%)" in one bullet and "Y% of things" with the count buried in a second sentence in the next.
- Pattern: `**X% (N units)** — description.`
- ~~"284 county websites (9.9%) turn an identified, polite bot away with..."~~ → "**9.9% (284 counties)** turn an identified, polite bot away — with..."
- ~~"85.2% of county websites let the bot in. That is 2,435 of 2,858."~~ → "**85.2% (2,435 counties)** let the bot in."
- A bullet with no natural percentage (a synthesis point, not a raw stat) doesn't need to force one in.

**Descriptive link text.** Never "click here" or "read more" alone — the link text should say what it goes to.

**Don't lead with "See" or "View."** "See the status guide," "See it in your dashboard," "View report" — state the fact or benefit directly and let the descriptive link text carry the reference; don't front-load the sentence, heading, or button with "See" or "View." When a sentence only points to a page, "Visit" works: "Visit Pulse for more." For a link or button that opens something, name it: "Open report."
- ~~"See the docs for how it works."~~ → "The docs explain how it works."
- ~~"## See it in your dashboard"~~ → "## Find your broken links" (name the benefit, not the act of looking)
- ~~"See Pulse for more."~~ → "Visit Pulse for more."
- ~~"View report"~~ → "Open report"

**Numerals.** Spell out one through nine; use numerals for 10 and above.

**Modified dates.** Whenever an existing page is edited, set its `modified` front matter to today's date (`YYYY-MM-DD`). New, unpublished pages get `date` only, no `modified`.

---

## Examples (good)

- "The site has a valid language code so screen readers pronounce content correctly."
- "You can compare two audits side by side to see what changed."
- "We built ScanGov to help teams find and fix accessibility issues before they reach users."
- "Add your domain, and we'll scan it within a few minutes."

## Anti-patterns (avoid)

- Passive voice: ~~"Alt text should be added to images."~~ → "Add alt text to images."
- Government-specific references outside government-specific content: ~~"Citizens rely on government websites for services."~~ → "People rely on digital services." ~~"See how your state or agency compares."~~ → "Track your progress."
- A colorful verb where a plain one works: ~~"Most arrive as scans."~~ → "Most are scans."
- A description that states a deadline or sells ScanGov: ~~"We found three risks, and ways to fix each one."~~ → "Learn about the accessibility of the website, the risks, and a solution." (say what the reader gets)
- Title case headings: ~~"Getting Started With ScanGov"~~ → "Getting started with ScanGov"
- Missing Oxford comma: ~~"Scan, review and fix."~~ → "Scan, review, and fix."
- Undefined acronym on first use: ~~"Check your CWV score."~~ → "Check your Core Web Vitals (CWV) score."
- Double quotes in a heading for emphasis: ~~Why "AI-ready" content matters~~ → Why AI-ready content matters
- A hand-styled table instead of the components pattern: ~~`<table class="table table-bordered table-hover shadow">`~~ → `<table class="table">` (border/hover/shadow are automatic)
- Leading with "See": ~~"See the status guide for what every badge means."~~ → "The status guide explains what every badge means."
- `<ol>` for a non-sequential list: ~~numbered list of unrelated features~~ → `<ul>` (steps only get `<ol>`)
- Bold text as a heading: ~~`<p><strong>Outcome.</strong> People can use it.</p>`~~ → `<h4>Outcome</h4>` then `<p>People can use it.</p>`. Use real headings (`h2`, `h3`, `h4`) for every label that introduces content, in order, without skipping a level. Use a `<dl>` for label and value pairs. Do not use `<strong>`, `<b>` or `fw-bold` for structure or emphasis unless asked.
