# Contributing to Lore & Matter

Lore & Matter welcomes verifiable corrections and responsible collaboration. You do not need to be a software developer to help improve the archive.

## Two Ways to Participate

### Option 1: Directly on GitHub ([`Loreandmatter/articles`](https://github.com/Loreandmatter/articles))
- **Edit any article directly:** Open the Markdown file in `articles/<locale>/<era>/<topic>/<slug>.md`, click the GitHub pencil icon, propose your edit, and cite supporting sources in your Pull Request.
- **Report a factual error or translation gap:** Open an [Error Report](https://github.com/Loreandmatter/articles/issues/new?template=01-report-error.yml) or [Source/Translation Issue](https://github.com/Loreandmatter/articles/issues/new?template=03-source-or-translation.yml).
- **Propose a new topic:** Open a [New Topic Proposal](https://github.com/Loreandmatter/articles/issues/new?template=02-propose-article.yml) or start a thread in [Discussions](https://github.com/Loreandmatter/articles/discussions).

### Option 2: Without a GitHub Account
Every article page on `loreandmatter.com` provides a built-in **Report an error** form that sends feedback directly to maintainers. You can also review our [public corrections policy](https://loreandmatter.com/en/corrections/) or write through the [contact page](https://loreandmatter.com/en/contact/).

## Scope Notice

The website source code, visual theme, build scripts, and image optimization pipeline remain private and are outside the public repository. Pull requests in `Loreandmatter/articles` should modify article Markdown files cleanly without altering site-routing metadata (`slug`, `conceptId`, `dateCreated`, `coverImage`).

## Standards for Factual Edits

1. Quote the exact claim to be revised and distinguish fact from interpretation.
2. Provide independently inspectable supporting sources. AI-generated answers are not primary evidence.
3. Keep historical dates, origins, and attributions precise; the earliest documented record is not automatically the invention date.
4. Preserve relevant measurements, conditions, uncertainty, counterexamples, and safety boundaries.
5. Review whether the same factual problem affects any of the six language versions (`sr`, `en`, `de`, `es`, `fr`, `pt`).
6. Avoid changing editorial timestamps (`dateUpdated`) for purely cosmetic or formatting edits.

Editors review submissions for evidence, clarity, safety, rights, and consistency. Submission does not guarantee publication or acceptance.

Please observe our [code of conduct](CODE_OF_CONDUCT.md) and [copyright and licensing guidance](docs/LICENSING.md).
