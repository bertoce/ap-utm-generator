# ARTPOWER UTM Link Generator

A lightweight tool for building tagged URLs to track audience flow from Instagram, LinkedIn, Substack, podcast, and other channels into artpower.io and tortoise.artpower.io via Google Analytics 4.

Built by Berto Ceballos for ArtPower.

## What it does

- Generates UTM-tagged URLs for any ArtPower marketing channel
- Auto-suggests the medium when you pick a source
- Pre-loaded with ArtPower's active campaigns
- "Copy & open Bitly" shortens the link in one step
- Includes tooltips and a how-it-works guide for new users

## Files

| File | Purpose |
|------|---------|
| `index.html` | Entry point for Vercel deployment (same as generator) |
| `UTM_Link_Generator.html` | The generator tool — open this locally |
| `UTM_Tagging_Guide.md` | Full naming conventions, rules, and examples for the team |
| `vercel.json` | Vercel static site configuration |
| `CHANGELOG.md` | Session history and change log |

## Deployment

Deployed via [Vercel](https://vercel.com) as a static site. No build step needed. Push to `main` and Vercel deploys automatically.

## The standard process

1. Open the tool, fill in Source, Medium, and Campaign (required)
2. Optionally add Content and Term for more specific tracking
3. Click **Copy & open Bitly** — copies your tagged URL and opens Bitly in a new tab
4. Paste into Bitly, get a short link, share it

## Note on index.html vs UTM_Link_Generator.html

Both files are identical. `index.html` is required as the Vercel entry point. `UTM_Link_Generator.html` is the named version for opening locally or sharing directly.
