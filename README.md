# site-from-socials

A Claude Code skill that builds a polished, deployable small-business website from the business's social media links alone, then publishes it to GitHub Pages.

You give it the URLs for a business's socials and listings (Instagram, Facebook, Yelp, Grubhub/Toast, Google profile). It harvests the real data, curates the business's own photos, matches the site's look to the brand, builds a clean static site, verifies it, and deploys.

## What it does

1. **Harvest** — pulls facts and photos from the business's own pages (Instagram's API is the workhorse; menu platforms are often blocked, so it falls back gracefully).
2. **Aesthetic** — derives the palette and type from the logo and photos; studies a larger company in the same industry for structure.
3. **Curate** — downloads photos at max resolution, views each one, keeps only high-quality shots.
4. **Build** — single static `index.html`, responsive, skeleton loaders, accessible, no dependencies.
5. **Verify** — headless-Chrome screenshots on desktop and mobile, checked before shipping.
6. **Deploy** — GitHub repo + Pages, returns a live link.

## Core principles

- Make nothing up — every fact traces to a provided link, conflicts get flagged.
- Only the business's own images, never stock or generated.
- Human language, no marketing slop.
- No emoji, no icons, no decorative pill chips — text-only, formatted well.
- No tacky gradients. Skeleton loaders on every image.

## Install

Copy `SKILL.md` into a folder named `site-from-socials` inside your Claude Code skills directory:

```
~/.claude/skills/site-from-socials/SKILL.md
```

Then invoke it in Claude Code with `/site-from-socials` followed by the business's URLs.

## Reference builds

- Sugar Milk Cafe (Naperville, IL)
- Afghani Box (Naperville, IL)
