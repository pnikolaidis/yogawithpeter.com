# Schedule block (no iframe)

`schedule-block.html` is a single **Custom HTML** block. On every page load it asks the
Google Calendar API for the next 30 days of events from the "Yoga with Peter" calendar
and draws them as cards in the site's palette and fonts (Kadence `--global-paletteN`
variables, Playfair Display headings, pill badges). No plugin, no iframe.

Previews from the real calendar data: [desktop](preview-desktop.png), [phone](preview-phone.png).

## One-time setup (about 10 minutes)

1. **Check the calendar is public.** In Google Calendar, open *Yoga with Peter → Settings and
   sharing → Access permissions* and confirm "Make available to public" is ticked with
   "See all event details". The current iframe only works if this is already on.
2. **Create an API key.** In https://console.cloud.google.com, create a project or pick one,
   then go to *APIs & Services → Library*, find **Google Calendar API** and click Enable.
   Then go to *APIs & Services → Credentials → Create credentials → API key*.
3. **Restrict the key.** Do this before you paste the key into the page, because the key
   is visible in the page source.
   - Application restrictions: **Websites**, add `https://yogawithpeter.com/*` and
     `https://www.yogawithpeter.com/*`.
   - API restrictions: **Restrict key → Google Calendar API** only.
4. **Paste the block.** In WordPress, go to *Pages → Schedule*, delete the block that holds
   the iframe, add a **Custom HTML** block and paste all of `schedule-block.html` into it.
   Replace `YOUR_API_KEY` in the `data-key="…"` line, then click Update.
5. **Home page (optional).** On *Pages → Home*, replace the "Upcoming classes" iframe
   HTML block the same way. Keep the HTML anchor `schedule` on the block (Advanced
   section of the block settings) so the "See the schedule" button still scrolls to it.

## Settings (attributes on the `<div id="ywp-schedule">`)

| Attribute | Default | Meaning |
|---|---|---|
| `data-days` | `30` | Days per page. "Earlier" / "Later" buttons step through pages |
| `data-pages` | `6` | How many pages ahead visitors can go (6 × 30 days ≈ 6 months) |
| `data-max` | `50` | Maximum events per page |
| `data-tz` | `America/New_York` | Time zone for the dates and times shown |

If the block is used twice on one page, give the second copy a different `id`; the
script looks for `ywp-schedule`.

## How events are shown

- **Title:** the event title. A trailing "(Studio - Town, ST)" moves to the location line.
- **Badge:** "Online" when the title says online/livestream/Zoom or the location is a
  URL. Otherwise "In person".
- **Location:** a street address links to Google Maps. A URL becomes "Join online".
- **Description:** shown as plain text. Only `http(s)` links are kept. Other HTML from
  the calendar is never put on the page.
- If the API fails or the key is missing, visitors see a short message and a link to
  the full Google Calendar.

## Troubleshooting

Open the page, press F12, and look at the Console for "Schedule load failed":
- `HTTP 403`: the key's website restriction doesn't match the page URL, or the
  Calendar API isn't enabled.
- `HTTP 404`: the calendar isn't public, or the calendar ID is wrong.

If you ever regenerate the page's blocks in code, see the note in the main README:
`wp.blocks.serialize()` empties HTML blocks, so this block must be pasted back as raw text.

When editing the script, avoid writing `a < b` (a less-than sign followed by a space). WordPress
reads it as the start of a tag, stops treating the rest as script, and turns `&&` after it into
`&#038;&#038;`, which breaks the block with a syntax error (the page then stays on
"Loading upcoming classes…"). Use `!==`, `Math.min`, or `b > a` instead.
