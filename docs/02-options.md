# Options to recover / recreate camtrg.cl

Context: the site is on Wix (see [01-current-site-analysis.md](01-current-site-analysis.md)). The person who maintained it in 2025–2026 lost the credentials. The domain is registered at NIC Chile to Paula Zepeda, a board member who built the early versions of the site.

There are two separate things to "get back":

1. **The domain** (`camtrg.cl`), controlled via **NIC Chile**. This is the critical one.
2. **The Wix site** (editor access), controlled via a **Wix account**. This is nice to have, not essential.

## Option A: Recover the Wix account (keep Wix)

The `3f2ca4_` media prefix has stayed constant since at least 2023. That suggests the site never left the original Wix account, which is likely **Paula's**. The 2025–26 maintainer may have been added as a collaborator, or may have been using a shared login.

Steps:
1. Paula tries "Forgot password" on wix.com with every email she may have used. Also try Google/Facebook login.
2. If the email itself is lost, go through Wix support's account recovery. They ask for proof of ownership: domain, site URL, billing details or last 4 digits of the card, site creation date.
3. Ask the group **who pays the Wix Premium plan**. The billing card and email identify the account owner, and that's the strongest proof for Wix support.
4. Once in: add a group-owned email as admin/co-owner, or transfer the site to a group account.

Pros: zero rebuild; editors keep the drag-and-drop tool they know.
Cons: recurring Wix cost; locked into Wix (no code export); this same problem can happen again.

## Option B: Recreate the site from the scraped content (move off Wix) ⭐ chosen (GitHub Pages, see [03-architecture.md](03-architecture.md))

The content is already recovered (`recovered/`). Rebuild it as a simple static site and point the domain to it.

- Stack: plain HTML/CSS or a small static generator (e.g. Astro or Eleventy). Content goes in Markdown/JSON so next year's update means editing text, not code.
- Hosting: free tier on GitHub Pages, Cloudflare Pages or Netlify. The hosting account should be owned by a **group email**, not a person.
- Dynamic parts, using things the group already uses:
  - Registration: Google Forms (already in use).
  - Registrant list / payment status: a Google Sheet behind the form, published or embedded (replaces Table Master).
  - Program: a Markdown/JSON file, or a published Sheet.
  - Contact: a `mailto:` link, or a free form service (e.g. Formspree / Web3Forms).
- Cutover: Paula (or whoever controls NIC Chile) changes the nameservers or DNS records at nic.cl to the new host. **No Wix access needed.** There's no email on the domain, so nothing else breaks.

Pros: free or near free, fast, fully owned by the group, versioned in git, easy annual updates.
Cons: someone does a one-time build (this project); non-technical editors need a simple workflow (e.g. editing Markdown on GitHub, or a git-backed CMS later if needed).

## Option C: Mirror the current Wix HTML as-is

Technically you can save the rendered pages (e.g. `wget --mirror`), but Wix pages depend on its JS runtime, iframes (Table Master, forms) and CDN. The result would be brittle, hard to edit, and still visually tied to Wix. **Not recommended.** Use the scrape as source content (Option B) instead.

## Option D: Rebuild on another site builder (Google Sites, WordPress.com, a new Wix account…)

This is viable if the group wants a non-technical editor without git. Google Sites is free and fits well with Google Forms/Sheets. Ownership must again sit with a group account.

## Recommended plan

1. **Now, in parallel:**
   - Ask Paula to confirm she can log in at **nic.cl** for `camtrg.cl`, and recover access if needed. This is the only access that's truly required.
   - Optionally, Paula attempts the Wix recovery (Option A), mainly to (a) cancel the Premium plan once migrated and (b) grab anything not visible publicly (form submissions, Table Master source data).
   - Ask who pays Wix, so the plan can be cancelled after cutover and nobody keeps paying for nothing.
2. Build the new site in this repo from `recovered/` (Option B).
3. Before cutover: copy the program tables from the live `/programa` page in a browser, and confirm where the registrant list data lives (likely a Google Sheet).
4. Cutover via NIC Chile DNS. Keep the old Wix site until the new one is verified.
5. **Governance, to avoid a repeat:** create a group Google account (e.g. `camtrg.org@gmail.com` or similar) that owns the hosting, the repo, the forms and sheets, and is a technical contact on NIC Chile. Consider moving the domain registrant to the organization (AstroErrantes Ltda. has a RUT) or keeping Paula with documented access.

## Questions for the organizers

- Can Paula log into nic.cl? Which email is the domain's contact?
- Who pays for Wix Premium, and on which card/email?
- Who owns the Google Forms/Sheets used for registration?
- What do they want improved in the new site (bilingual? past-editions archive? online payments?)
- Does the 2027 edition (XIII) already have dates and a venue?
