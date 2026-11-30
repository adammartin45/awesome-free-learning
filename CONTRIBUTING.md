# Contributing

Thanks for wanting to add something. This list stays useful only if the bar stays high.

## What belongs here

An entry needs all four:

1. **Free to access.** The core material must be usable at no cost. "Free trial", "first lesson free", and paywalled archives do not qualify. A free course with an *optional* paid certificate is fine — mark it 🏆 and say so in the Access column.
2. **Watchable, readable, or downloadable.** Courses, lecture series, open textbooks, technical references, video instruction. Not a shop, not a newsletter signup.
3. **Professional or scholastic.** Trade-school and university curricula, government and research-institute publications, professional association material, or technical instruction from a working practitioner. No content farms, no SEO recipe blogs, no "10 hacks" videos.
4. **Credible provider.** A named institution, association, agency, or an individual with demonstrable standing in the craft.

## What does not belong

- Affiliate-driven roundups and link farms
- Paywalled or login-walled material presented as free
- Pirated copies of commercial books or courses
- Anything that is mostly an advertisement for a paid product

Advocacy organisations are allowed, but they go in a clearly labelled section and are described as advocacy rather than neutral reference.

## How to add an entry

Open a pull request editing `README.md`. Match the existing row format exactly:

```markdown
| <a href="URL" target="_blank" rel="noopener noreferrer">Name</a> | Provider | Level | Format | Access |
```

- **Level** — one of `Foundational`, `Beginner`, `Intermediate`, `Advanced`, `Professional`, or `All`.
- **Format** — symbols from the Legend table in the README. Combine them where more than one applies.
- **Access** — plainly state what is free and what costs money. Note the licence when the source states one (e.g. `Free (CC BY)`).

Then:

- Add the entry under the most specific existing heading. Only create a new heading if nothing fits.
- **If you add a heading, add it to the Contents list too**, with a matching anchor.
- Keep rows in a sensible order within a table — roughly most broadly useful first.
- Check the link works and actually lands on the material, not a redirect to a sales page.

## Crafting section

The Crafting section is a scaffold awaiting an import from the Crafting Hub collection. Replace the `_To be imported_` placeholder rows; please don't restructure the headings, since the anchors are referenced elsewhere.

## Reporting a dead or changed link

Open an issue with the entry name and what you found — a 404, a paywall that went up, or a moved URL. Dead links get fixed or removed.
