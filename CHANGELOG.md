# CHANGELOG
*Running log of sessions — what was done, decided, and learned.*

---

## [2026-04-01] — UTM Tagging System Built + Deployed to GitHub

### Accomplished
- Built the full UTM tagging system for ArtPower from scratch — naming conventions, generator tool, and team guide
- Implemented UTM naming conventions for all ArtPower channels: Instagram, LinkedIn, Substack, podcast, email, Twitter, TikTok, QR codes, partner outreach
- Built `UTM_Link_Generator.html` — a self-contained interactive tool with dropdowns, live URL preview, tooltips for beginners, session history, and "Copy & open Bitly" integration
- Wrote `UTM_Tagging_Guide.md` — full reference doc covering the 3-step process, naming rules, common scenarios, and what we can measure in GA4 once live
- Added a "How it works" collapsible panel to the generator with a 4-step walkthrough aimed at non-technical users (Cameron and team)
- Added tooltips to every field in the generator so the team can use it without reading the guide
- Integrated Bitly shortening as step 3 of the standard workflow — "Copy & open Bitly" copies the tagged URL and opens Bitly in one click
- Created the `AP-Marketing/` folder as the new home for all marketing-related tooling
- Initialized git repo, added `vercel.json`, and set up the project for Vercel static deployment
- Added README.md documenting the tool, file structure, and standard process

### Decisions Made
- **AP-Marketing/ folder created** — UTM work lives here rather than AP_Data/, since this is a marketing operations tool, not a data analysis artifact
- **Both index.html and UTM_Link_Generator.html kept** — `index.html` is the Vercel entry point; `UTM_Link_Generator.html` is the named version for local use. They are identical files
- **Bitly as default shortener** — chosen for zero-setup and team familiarity; noted that Short.io or a custom `go.artpower.io` domain is the natural next step once the team is consistently tagging links
- **"Copy short" button hidden by default** — only appears when Content or Term fields have values, preventing confusion when both buttons would produce identical output
- **Destination URLs scoped to two options** — `artpower.io` and `tortoise.artpower.io` only; `/rate-calculator` and `/resources` removed after confirming those paths don't exist
- **Deploying from utm-tagging/ directly** — rather than a separate repo, the utm-tagging folder itself is the git repo, living inside the user's existing AP_Automation folder on their machine

### Learnings
- UTM tagging is only half the workflow — shortening is equally important for social posting and should be built into the tool flow, not treated as a separate step
- The "How it works" panel + tooltips add meaningful value for a team that may not have analytics backgrounds; don't assume familiarity with GA4 concepts
- Keeping `index.html` and the named HTML file in sync is a potential maintenance risk — if the generator gets updated, both files need to be updated. Worth automating or consolidating in a future session
- The `AP_Data/utm-tagging/` folder is now empty (files moved to `AP-Marketing/`) but can't be deleted due to mount permissions — not a functional issue

### Files Changed
- `UTM_Link_Generator.html` — created; interactive UTM generator with tooltips, Bitly integration, session history
- `index.html` — created; identical to UTM_Link_Generator.html, required for Vercel deployment
- `UTM_Tagging_Guide.md` — created; full team reference doc for UTM naming conventions and process
- `vercel.json` — created; Vercel static site config
- `.gitignore` — created; excludes .DS_Store
- `README.md` — created; project overview, file map, deployment notes, standard process
- `CHANGELOG.md` — created (this file)
- `AP-Marketing/` folder — created as new top-level marketing folder in AP_Automation
- `AP_Data/utm-tagging/` — now empty; files moved to AP-Marketing/utm-tagging/
