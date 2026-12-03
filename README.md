# Laughing Buddha Homestay website

Rebuild of https://laughingbuddhahomestay.com as a fast static site, replacing the current WordPress site.

- **Property:** Laughing Buddha Homestay, KIIT Road, Patia, Bhubaneswar
- **Owner:** Pradipta Ray. Every change is approved by the owner before it is committed, pushed or deployed.
- **Hosting (planned):** Netlify, auto-deployed from this repo, with a deploy preview for every branch.
- **Booking engine:** Stayflexi

## How the site will be built

- Plain HTML and CSS with minimal JavaScript. No page builder, theme or framework.
- All business facts (address, rooms, policies, distances, FAQs) live in one place under `data/`, and every page, the schema, the sitemap and `llms.txt` are generated from it. Change a fact once and it updates everywhere.
- Every existing URL on the live site keeps its exact address. Old URLs that are retired get a 301 redirect.
- No room prices on the site. Every booking button says "Check today's rate" and opens the booking engine.
- Nothing unconfirmed is published. Open items stay as visible placeholders in drafts until the owner confirms them.

## Status

Planning and audit stage. The build has not started yet. See `CHANGELOG.md`.

## Rules for anyone working on this repo

1. Don't change any existing URL.
2. Don't invent facts. Only confirmed business facts go on the site.
3. Record every change in `CHANGELOG.md` (date, what changed, which URL).
4. No commit, push or deploy without the owner's approval.
