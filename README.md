# yeasinahammed.com

Source of my personal portfolio website, live at **[yeasinahammed.com](https://yeasinahammed.com)**.

I am a Product Manager in Dhaka, Bangladesh, working across fintech and logistics: payments, wallets, QR, credit, and settlement. This site is my public home: portfolio, consulting offer, and writing.

## What's on the site

- **Homepage** (`index.html`): career story, field-first product work, certifications, achievements, and community contributions
- **Consulting** (`consulting/index.html`): freelance product management consulting: product audit and strategy, 0-to-1 builds, fintech and payments, marketplace and logistics, PM mentorship and interview prep
- **Insights** (`insights/`): long-form articles, including
  - Credit scoring for undocumented workers
  - What a fintech product manager actually does in Bangladesh
  - What a payments product manager does in Bangladesh
  - What makes the best product manager in Bangladesh
  - The AI product manager journey
  - How to become a product manager in Bangladesh
  - Product manager freelance side income
  - 100 tech terms every product manager should know (glossary)
- **About / Contact / Terms** (`about/`, `contact/`, `terms/`): the contact form saves messages to a Firebase Firestore backend with create-only, validated rules and no public read
- **Agent-ready layer**: `llms.txt`, a Markdown homepage (`index.md`), Organization/WebSite structured data, and an MCP server card (`.well-known/mcp/server-card.json`), so AI agents can read the site as cleanly as people can
- **Analytics**: Google Analytics 4 on the public pages

## Engineering notes

- Hand-built static HTML/CSS/JavaScript, no framework, no build step; the homepage is about 112 KB
- Mobile-first, full-page scrolling, full-width tappable targets
- Photos and media live on the live site under `/assets/` and are not in this repository; page images will not load from a bare clone
- `.htaccess` serves the Markdown homepage to clients that ask for it and emits Link headers

## Repository contents

| Path | What it is |
| --- | --- |
| `index.html` | Homepage |
| `consulting/index.html` | Consulting page |
| `insights/` | Insights index and eight articles |
| `about/`, `contact/`, `terms/` | Supporting pages |
| `llms.txt`, `index.md` | Agent-readable site summary and Markdown homepage |
| `.well-known/mcp/server-card.json` | MCP server card |
| `.htaccess` | Server rules for Markdown serving and Link headers |
| `sitemap.xml`, `robots.txt` | Search-engine sitemap and crawl rules |

---

Built by **Yeasin Ahammed**, Product Manager, Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) · [LinkedIn](https://www.linkedin.com/in/yeasin-ahammed)
