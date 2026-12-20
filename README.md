# llms.txt Generator & Validator

Create a standards-compliant `llms.txt` file to guide AI crawlers and language models through your site, or validate an existing file for H1 heading, blockquote summary, H2 sections, and Markdown link syntax.

**Try it live:** https://freeopensourcetools.com/llms-txt-generator/

## Features

- Generator: site name (H1), blockquote summary, optional context, and H2 sections with `- [Title](URL): Description` links
- Validator: checks for a single H1, blockquote summary, H2 sections, duplicate sections/URLs, relative or invalid URLs, missing descriptions, and bare URLs
- Live line/character/token estimate, copy and download as `llms.txt`
- Embeddable iframe snippet with attribution (height clamped 400–2000 px)
- 100% client-side: no uploads, no tracking, no external dependencies; works offline

## Method

The generator emits Markdown following the proposed llms.txt format: one `# H1`, a `> blockquote` summary, then `## H2` sections (including the conventional `## Optional` section for secondary links) containing Markdown links. The validator parses the same structure line by line and reports errors, warnings, and passes. Token counts are a rough estimate (characters ÷ 4).

## Licence

MIT — see [LICENSE](LICENSE). Created by [FreeOpenSourceTools.com](https://freeopensourcetools.com/).
