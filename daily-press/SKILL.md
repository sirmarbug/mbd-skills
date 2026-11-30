---
name: "daily-press"
description: "Daily newspaper in English as Kindle-ready HTML: up to 10 stories per category from the last 24 h on Apple, technology, AI, games, science, football and other positive events."
---

# Daily press

Creates a daily newspaper in English as a single HTML file that looks good in a browser and works with Kindle ("Send to Kindle").

## Time range and number of stories

- Fixed range: the 24 hours before the issue. Do not widen the window to fill gaps.
- If the user gives a different range (e.g. "the last 5 days"), use theirs.
- **At most 10 stories** per category. Fewer is fine: pick only events that really matter, with no padding.
- If a category has no important news, leave it out of the whole issue (table of contents, Short news and Full news).
- Always establish the current date and use it in search queries.
- A topic that started earlier may appear only if new facts emerged in the last 24 hours. Give exact dates in the article.

## Categories (always in this order)

1. **Apple** – only Apple of Cupertino: products, systems (iOS, macOS, watchOS, visionOS), App Store and developer policy, financial results, legal disputes, regulation affecting Apple, leaks from credible sources (e.g. Bloomberg/Mark Gurman, 9to5Mac, MacRumors). Clearly mark leaks and rumours as unofficial.
2. **Technology** – Big Tech, semiconductors, cloud, hardware, the technology market and law. Apple news goes in the Apple category.
3. **Artificial intelligence** – models, research, tools for developers and agents, AI regulation.
4. **Video games** – releases, sales, the industry, announcements.
5. **Science** – discoveries, research, space, medicine, mathematics.
6. **Football** – only these competitions:
   - leagues: English Premier League, Spanish La Liga, Italian Serie A;
   - European cups: Champions League, Europa League, Conference League (and the UEFA Super Cup);
   - national teams: matches and camps, qualifiers and tournaments (World Cup, Euros, Nations League).
   Always check scores, scorers and goal minutes in at least one match source (e.g. ESPN, Sky Sports, FotMob, uefa.com, legaseriea.it).
7. **Other** – other important world events, **positive or neutral only**, that leave the reader with good energy: breakthroughs, records, successes, culture, sport other than football, conservation, interesting initiatives, good news for people. **Do not include** wars, conflicts, attacks, disasters, accidents, crime, death and tragedy, crises, political disputes or other depressing topics.

## Research

- Use WebSearch (extended mode for fresh news) and WebFetch. Search separately for each category, and in football separately for each league, the cups and national teams.
- For each article, collect concrete facts from at least one and preferably two sources: who, what, when, numbers, context.
- Prefer primary sources (company announcements, Apple Newsroom, ESA/NASA, scientific journals, official league and UEFA sites) over aggregators.
- Check publication dates and reject old texts that the search engine shows as new (republications).
- Do not make up facts. If something could not be confirmed, leave the detail out or state the uncertainty.

## Writing

- Everything in English, whatever the language of the sources. Convey the content of foreign-language sources in English.
- Do not copy source articles verbatim. Write each text from scratch in your own words, based on the facts; quotes should be rare and short.
- **Short news**: 2–3 sentences per event, with the key facts and numbers.
- **Full news**: a full article of 250–400 words: lead, details, context, significance. A kicker at the top (section · topic) and a meta line (place/source · date).
- Under each full article, a "Sources:" list linking to the pages actually used.
- No introduction, no paragraphs about how the newspaper was made, no subtitle under the "Short news" heading.

## HTML file structure

Order of elements:

1. Masthead: issue date, title "DAILY PRESS", subtitle listing the categories present in the issue, date range.
2. Table of contents (id="toc") – **Short news only** and its categories in the fixed order (links to #s-apple, #s-tech, #s-ai, #s-games, #s-science, #s-football, #s-other). Do not list full articles in it.
3. Short news section (id="short"): category headings and summaries; the title of each summary links to the full article.
4. Full news section: each category starts on a new page, in the same order. Article ids: ap1–ap10 (Apple), t1–t10 (technology), a1–a10 (AI), g1–g10 (games), n1–n10 (science), p1–p10 (football), i1–i10 (other). Under each article, an "↑ Contents" link to #toc.
5. Footer with the issue date and an "↑ Back to top" link.

Kindle requirements: no JavaScript, images or external fonts; simple CSS; page breaks with `page-break-before: always`; UTF-8 encoding; `lang="en"`.

Use this CSS (unchanged, unless the user asks):

```css
body { font-family: Georgia, "Bookerly", "Times New Roman", serif; line-height: 1.55; color: #111; background: #fff; margin: 0 auto; padding: 1em 1.2em 3em; max-width: 42em; }
h1, h2, h3, h4 { font-family: Georgia, serif; line-height: 1.25; }
.masthead { text-align: center; border-bottom: 3px double #111; padding-bottom: 0.6em; margin-bottom: 1em; }
.masthead h1 { font-size: 2.3em; letter-spacing: 0.04em; margin: 0.2em 0 0.1em; }
.masthead .sub { font-style: italic; margin: 0; }
.masthead .date { font-variant: small-caps; letter-spacing: 0.08em; margin: 0.4em 0 0; }
h2.section { font-size: 1.6em; border-bottom: 1px solid #111; padding-bottom: 0.2em; margin-top: 1.4em; }
h2.part { font-size: 1.9em; text-align: center; margin-top: 0.5em; border-bottom: 3px double #111; padding-bottom: 0.3em; }
h3 { font-size: 1.25em; margin-bottom: 0.3em; }
p { margin: 0.5em 0; text-align: justify; }
.kicker { font-variant: small-caps; letter-spacing: 0.06em; font-size: 0.9em; margin-bottom: 0; }
.meta { font-style: italic; font-size: 0.9em; margin-top: 0; }
.short { margin: 0.4em 0 1em; }
.toc ol { padding-left: 1.4em; }
.toc li { margin: 0.15em 0; }
.toc > ol > li { margin-top: 0.6em; font-weight: bold; }
.toc > ol > li ol li { font-weight: normal; }
.sources { font-size: 0.85em; margin-top: 0.6em; }
.sources ul { padding-left: 1.2em; margin: 0.2em 0; }
.back { font-size: 0.85em; text-align: right; margin-top: 0.4em; }
hr { border: 0; border-top: 1px solid #999; margin: 1.6em 0; }
a { color: #111; }
.pb { page-break-before: always; break-before: page; }
article { margin-bottom: 1.4em; }
```

Template for a single summary:

```html
<p class="short"><b><a href="#ap1">Event title.</a></b> Two or three sentences of summary.</p>
```

Template for a full article:

```html
<article id="ap1">
<p class="kicker">Section · Topic</p>
<h3>Title</h3>
<p class="meta">Place / source · date</p>
<p>…text…</p>
<div class="sources"><b>Sources:</b><ul><li><a href="URL">Source title</a></li></ul></div>
<p class="back"><a href="#toc">↑ Contents</a></p>
</article>
<hr>
```

## Check before sending

Run a short Python script that checks:
- no category has more than 10 articles,
- the number of summaries (`class="short"`) equals the number of articles (`<article id=`),
- every `href="#…"` has a matching `id`, and the table of contents has no links to empty categories,
- categories appear in this order: Apple, Technology, Artificial intelligence, Video games, Science, Football, Other,
- tags are closed correctly (html.parser).

Also review the Other category and remove any story with a negative tone.

Fix all problems before you send the file.

## Delivery

- File name: `daily-press-YYYY-MM-DD.html` (issue date).
- Send the file with SendUserFile (display: attach). If that tool is unavailable, save the file in the working directory and give its full path or a download link.
- In the reply, 2–4 sentences: how many stories are in the issue, which categories were left out for lack of news, and any caveats (e.g. estimates instead of official data, an article based on an aggregator). Do not repeat the newspaper's content.
- When the skill runs in a scheduled task (no user present), do not ask questions: use the defaults and send the file.
