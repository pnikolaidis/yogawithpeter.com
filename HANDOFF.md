# Handoff: publishing the Schedule and Policies changes (written 2026-12-13)

For the Claude session on Peter's Mac that drives his browser. Nothing in this repo deploys:
the live site is WordPress at https://yogawithpeter.com/wp-admin/, and every change below is made
there by hand. Read [README.md](README.md) first for the site stack and gotchas.

| Change | PR | Branch | Code to paste | Notes |
|---|---|---|---|---|
| Schedule without iframe | #1 | `claude/awesome-hypatia-85nzgy` | `schedule/schedule-block.html` | `schedule/README.md` |
| Venmo / Apple Cash buttons on Policies | #2 | `claude/policies-pay-links` | `policies/pay-block.html` | `policies/README.md` |

Get the files from GitHub (PR → Files changed → "View file" → Raw), or with
`gh api repos/pnikolaidis/yogawithpeter.com/contents/<path>?ref=<branch> -H "Accept: application/vnd.github.raw"`.
Paste the **whole** file. It has its own `<style>` and `<script>`.

## Needs Peter (ask, don't guess)

1. **Google API key** for the schedule. Peter creates it in Google Cloud Console (steps in
   `schedule/README.md`). It must be restricted to the websites `https://yogawithpeter.com/*` and
   `https://www.yogawithpeter.com/*`, and to the Google Calendar API, **before** it goes on the page.
2. **Apple Cash phone number or email** for the Policies block (`APPLE_CASH_TO`, two places).
   It is not anywhere in the repo or on the current site.

## How to paste a block reliably

- Use a **Custom HTML** block (block inserter → "Custom HTML"). Pasting into a paragraph block
  converts or escapes the code.
- Alternative that suits browser automation: open the Code editor (⋮ menu → Code editor, or
  ⇧⌥⌘M), and insert the code wrapped as
  `<!-- wp:html -->` + newline + code + newline + `<!-- /wp:html -->`, then switch back to the Visual editor.
- Do **not** regenerate page content with `wp.blocks.serialize()`. It empties HTML blocks (see README).
- `<style>`/`<script>` survive only for a user with the `unfiltered_html` capability (Administrator on a
  single site). If they get stripped on save, stop and tell Peter.
- After **Update**, view the live page in a private window to bypass the editor preview.
  If the old content still shows, purge caches (Sucuri plugin → firewall cache clear, if the WAF is on).

## 1. Policies (PR #2), do this first: no external setup needed apart from the number

Live page facts (read 2026-12-13): the page body is one paragraph about payment, then
pre-payment validity, the 24-hour notice and refund policy, and the waiver PDF link. Current links:
- Venmo: `https://account.venmo.com/u/Peter-Nikolaidis` (correct; already used by the new block).
- "Cash app (Square)" → `https://cash.app/` and "ApplePay Cash" → `https://www.apple.com/apple-cash/`.
  These are the companies' home pages, **not** Peter's accounts.

Steps:
1. Pages → Policies → Edit. Insert a Custom HTML block as the **first** block with `policies/pay-block.html`.
2. Replace `APPLE_CASH_TO`: in `href="sms:…"` use digits with country code (`sms:+16175550100`);
   in the help text use a readable format. If Peter gives an email instead, `sms:name@example.com` is unverified: test it on his iPhone, or show the email as text only and drop the button link.
3. In the existing "Acceptable forms of payment…" sentence, **unlink** "Cash app (Square)" and
   "ApplePay Cash" (keep the words). Leave the Venmo link and all other text, including the waiver link.
4. Confirm the page's Kadence setting "Transparent Header" is Disable (it should already be).
5. Update. Check on desktop and at phone width: the card is at the top, the Venmo button opens Peter's
   Venmo profile, and `https://yogawithpeter.com/policies/#pay` scrolls to the card.
   The Apple Cash `sms:` button only does something on an iPhone/Mac with Messages. Ask Peter to tap it.
6. Remind Peter to ask Ascension to send `https://yogawithpeter.com/policies/#pay`.
7. If live looks right, Peter merges PR #2 (or say it's ready).

## 2. Schedule (PR #1), needs the API key

Calendar: `qbgu5b8hf5lq78i4u525m8bgmo@group.calendar.google.com` ("Yoga with Peter", America/New_York).
The block calls `https://www.googleapis.com/calendar/v3/calendars/<id>/events?key=…&singleEvents=true&orderBy=startTime…`
from the visitor's browser, so the calendar must be **public with "See all event details"**
(Google Calendar → the calendar's Settings and sharing → Access permissions). Check this first.

Steps:
1. Before touching WordPress, test the key in the browser. Open:
   `https://www.googleapis.com/calendar/v3/calendars/qbgu5b8hf5lq78i4u525m8bgmo%40group.calendar.google.com/events?singleEvents=true&orderBy=startTime&maxResults=3&timeMin=2026-12-01T00:00:00Z&key=KEY`
   - JSON with `items`: good.
   - 403 "referer blocked": expected when opened directly, because of the website restriction. The real check is step 4.
   - 404 / notFound: the calendar isn't public.
   - 403 "API not enabled": enable Google Calendar API in that Cloud project.
2. Pages → Schedule → Edit. Note the existing iframe block's content (copy it to a scratch note
   for rollback), then replace that block with a Custom HTML block containing `schedule/schedule-block.html`.
   Set `data-key="…"` to the key. Keep any intro text and the booking (Calendly) link already on the page.
3. Update, then load https://yogawithpeter.com/schedule/ in a private window.
4. Expected: month headings and one card per class (date badge, time, In person / Online badge,
   location). Upcoming events at time of writing: Wed 6–7 PM Yin at The Corner Studio (Medford),
   Fri Dec 18 12–1 PM Flow and Restore, Sun 10:30 AM–12 PM Yin (Online), and Sun Jan 10/24 Ascension in-person plus Online.
   If you see "The schedule could not be loaded", open DevTools → Console and look for
   "Schedule load failed: HTTP nnn" (403 = key restriction or API not enabled; 404 = calendar not public).
5. Optional, only if Peter wants it: Pages → Home, "Upcoming classes" section. Replace the iframe HTML
   block the same way. The block's **HTML anchor must stay `schedule`** (Block settings → Advanced)
   because the hero button "See the schedule" links to `#schedule`. The script finds its container by
   `id="ywp-schedule"`, so use only one copy per page.
6. Peter merges PR #1.

Rollback for either page: Edit → ⋮ → Revisions (or paste back the saved iframe), Update.

## After publishing

- Update README.md: "Home page structure" item 7 and "Calendar feed" if the iframe is gone everywhere.
- Mark the checklists in PR #1 and PR #2.
