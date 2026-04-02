# ArtPower UTM Tagging Guide
*How we track where our audience comes from and what drives them to artpower.io*

Last updated: April 1, 2026

---

## What This Is

UTM tags are small pieces of text added to the end of a URL. When someone clicks a tagged link, Google Analytics automatically records where they came from, what campaign brought them, and what specific piece of content they clicked. This lets us answer questions like: "Did that LinkedIn post about v1.7 actually drive traffic?" or "Which platform sends us the most engaged visitors?"

Every link the team shares publicly that points to artpower.io or tortoise.artpower.io should be tagged.

---

## The Standard Process

1. **Generate the tracking link** using the generator tool (UTM_Link_Generator.html). Fill in source, medium, and campaign at minimum.
2. **Copy the URL and drop it into the [AP Link Tracker](https://docs.google.com/spreadsheets/d/1LPLDzkFV-VzXK7tSIqNAs6ptDgeP2NNNieNyOOI3k0k/edit).** Paste a brief description of the link in column A (e.g. "artpower.io link for LinkedIn post about Pitt Conference") and the tracking link in column B. That's your part done.
3. **Berto shortens it.** He'll take the tracking link, create a short link via the Linkly AP account, and add it to column C.
4. **Use the short link from column C in your post.** The tracking still works. Linkly redirects through the tracking link and Google Analytics captures everything automatically.

> Cameron and Laini handle steps 1 and 2. Berto handles steps 3 and 4.

---

## The Five UTM Parameters

| Parameter | What it answers | Required? |
|-----------|----------------|-----------|
| `utm_source` | Where did the click come from? | Yes |
| `utm_medium` | What type of channel is it? | Yes |
| `utm_campaign` | What campaign or initiative is this part of? | Yes |
| `utm_content` | Which specific post or link was it? | Optional but recommended |
| `utm_term` | What keyword or topic? | Optional |

---

## Our Naming Conventions

All values are **lowercase**, use **hyphens** instead of spaces, and stay **consistent** across the team. Consistency is what makes Google Analytics data readable. If Cameron tags a link as "Instagram" and Berto tags one as "ig", Google Analytics treats those as two separate sources.

**Only use:** lowercase letters (`a-z`), numbers (`0-9`), and hyphens (`-`)

**Never use:** spaces, periods (`.`), slashes (`/`), ampersands (`&`), question marks (`?`), hashes (`#`), plus signs (`+`), percent signs (`%`), or uppercase letters. These will break the URL or corrupt the data in Google Analytics. The generator strips them automatically, but good to know if you're ever building a link manually.

### utm_source (the platform)

| Platform | Value |
|----------|-------|
| Instagram | `instagram` |
| LinkedIn | `linkedin` |
| Substack | `substack` |
| Podcast (any host) | `podcast` |
| Email newsletter | `email` |
| Twitter / X | `twitter` |
| Facebook | `facebook` |
| TikTok | `tiktok` |
| Partner site / cross-promo | `partner-[name]` (e.g. `partner-culturesoure`) |
| QR code (events, print) | `qr` |
| Direct outreach / DMs | `outreach` |

### utm_medium (the channel type)

| Type | Value | When to use |
|------|-------|-------------|
| Social media post | `social` | Instagram, LinkedIn, Twitter, Facebook, TikTok posts |
| Social bio link | `social-bio` | Link in bio (Instagram, TikTok, LinkedIn) |
| Social story / reel | `social-story` | Instagram stories, reels, LinkedIn stories |
| Email | `email` | Newsletter, drip, one-off email blasts |
| Podcast | `podcast` | Show notes, episode descriptions |
| Blog / article | `blog` | Substack posts, guest articles |
| Paid ad | `paid` | Any paid campaign |
| Partner referral | `referral` | Links from partner sites |
| Event / print | `event` | QR codes, flyers, conference handouts |

### utm_campaign (the initiative)

Use a short, descriptive name for the campaign or initiative. Format: `yyyy-mm-description`

Examples:
- `2026-03-v17-launch` (v1.7 release announcement)
- `2026-04-pit-conference` (Pittsburgh conference)
- `2026-04-podcast-restart` (podcast relaunch push)
- `ongoing-rate-calculator` (evergreen rate calculator promo)
- `ongoing-community` (general community growth)
- `ongoing-resource-studio` (resource studio awareness)

For one-off posts that aren't part of a campaign, use: `2026-04-organic` (month of posting + organic)

### utm_content (the specific post)

This is where you identify the exact piece of content. Keep it short but specific.

Examples:
- `artist-spotlight-marcos` (specific artist feature)
- `rate-calc-tip-3` (third tip in a rate calculator series)
- `bio-link` (the persistent link in your bio)
- `carousel-slide-cta` (the CTA slide in a carousel)
- `episode-42-shownotes` (podcast episode 42 show notes link)

### utm_term (optional, for topics)

Use this to tag the topic or theme when useful for analysis.

Examples:
- `budgeting`
- `community`
- `rate-calculator`
- `opportunities`
- `artist-income`

---

## Putting It Together

A tracking link looks like this:

```
https://artpower.io/resources?utm_source=instagram&utm_medium=social&utm_campaign=2026-04-organic&utm_content=resource-tip-budgeting&utm_term=budgeting
```

The base URL is whatever page you want to send people to (homepage, rate calculator, resources, etc.). The UTM parameters go after a `?` and are joined by `&`.

---

## Quick Reference: Common Scenarios

### Instagram post linking to homepage
```
https://artpower.io?utm_source=instagram&utm_medium=social&utm_campaign=2026-04-organic&utm_content=post-community-spotlight
```

### Instagram bio link
```
https://artpower.io?utm_source=instagram&utm_medium=social-bio&utm_campaign=ongoing-community&utm_content=bio-link
```

### LinkedIn v1.7 launch announcement
```
https://artpower.io?utm_source=linkedin&utm_medium=social&utm_campaign=2026-03-v17-launch&utm_content=launch-announcement
```

### Substack article linking to rate calculator
```
https://artpower.io/rate-calculator?utm_source=substack&utm_medium=blog&utm_campaign=2026-04-organic&utm_content=rate-calc-deep-dive
```

### Podcast episode show notes
```
https://artpower.io?utm_source=podcast&utm_medium=podcast&utm_campaign=2026-04-podcast-restart&utm_content=episode-1-shownotes
```

### Pittsburgh conference QR code
```
https://artpower.io?utm_source=qr&utm_medium=event&utm_campaign=2026-04-pit-conference&utm_content=keynote-handout
```

### Email newsletter CTA
```
https://artpower.io/resources?utm_source=email&utm_medium=email&utm_campaign=2026-04-newsletter&utm_content=cta-button
```

### Partner cross-promo (e.g. Culture Source)
```
https://artpower.io?utm_source=partner-culturesource&utm_medium=referral&utm_campaign=2026-04-partner-push&utm_content=featured-link
```

---

## How This Shows Up in Google Analytics

Once tagged links are in use, you can find the data in Google Analytics under:

- **Reports > Acquisition > Traffic Acquisition** — shows sessions by source/medium
- **Reports > Acquisition > User Acquisition** — shows new users by first touch source
- **Explore > Free Form** — custom breakdowns by campaign, content, term

In our weekly dashboard, we can add a "Traffic Sources" section that pulls directly from these UTM values to show which platforms and campaigns are driving visits and sign-ups.

---

## Rules for the Team

1. **Every public link to artpower.io gets tagged.** No exceptions.
2. **Use the generator tool** (UTM_Link_Generator.html) to build links. Don't type UTM parameters by hand.
3. **Lowercase everything.** Google Analytics treats "Instagram" and "instagram" as different sources.
4. **Hyphens, not underscores or spaces.** `v17-launch`, not `v17_launch` or `v17 launch`.
5. **Be consistent with campaign names.** Check what campaign names are already in use before creating a new one.
6. **Update this guide** if you add a new source or campaign pattern.
7. **Never post the tracking link directly.** It's too long for social. Drop it in the spreadsheet and wait for the short link from Berto. Shortening does not affect tracking.

---

## What We Can Answer Once This Is Running

- Which platform sends the most traffic to artpower.io?
- Which specific posts or campaigns convert visitors to app downloads?
- Does podcast content drive different behavior than social?
- When Cameron posts about community vs. resources, which topic drives more visits?
- Are event QR codes (like the Pittsburgh conference) worth the effort?
- What's the full journey: social post > website visit > app download?

This is the first piece of closing the social-to-GA-to-app loop.
