# Policies page: "Pay for class" callout

People who sign up at Ascension get a link to the Policies page and then can't find the
Venmo link. `pay-block.html` puts a large "Pay with Venmo / Pay with Apple Pay" card at
the very top of the page, before any policy text, with full-width buttons on phones.

Previews: [desktop](preview-desktop.png), [phone](preview-phone.png).

## Install (about 5 minutes)

1. WordPress → Pages → Policies → Edit.
2. Click above the first block, add a **Custom HTML** block, and paste all of `pay-block.html`.
   The Venmo button already uses the page's current link, `https://account.venmo.com/u/Peter-Nikolaidis`.
3. Replace `APPLE_CASH_TO` in **both** places with the phone number (or email) your Apple Cash
   receives at: digits with country code in the `sms:` link (e.g. `sms:+16175550100`), and
   however you like it written in the help line.
4. In the existing "Acceptable forms of payment" sentence, remove the links on
   "Cash app (Square)" and "ApplePay Cash". They go to `cash.app/` and `apple.com/apple-cash/`,
   which are the companies' home pages, not to you.
5. Update, then open the page on your iPhone and tap both buttons to check them.

### Why Apple Cash isn't a normal link

Apple Cash has no public "pay me" web page. Apple documents sending only through
Messages, Wallet, or Tap to Cash (https://support.apple.com/105013). The button opens a Messages
thread to your number; the payer taps + then Apple Cash. On a computer it does
nothing useful, so the number is also printed below the buttons.

### Cash App (optional)

If you have a $Cashtag, Cash App gives you a public pay link at `https://cash.app/$yourcashtag`
(https://cash.app/help/3123). Add a third button by copying the Venmo `<a>` line and changing
the link and text.

## Give Ascension the direct link

Ask Ascension to send **https://yogawithpeter.com/policies/#pay** instead of the plain
Policies link. It opens the page scrolled to the payment buttons.

## Editing later

- Button text: change "Pay with Venmo" / "Pay with Apple Pay" in the block.
- Colors follow the Kadence palette (Customizer → Colors): Venmo uses the sage accent,
  Apple Pay the dark ink colour.
