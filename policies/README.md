# Policies page: "Pay for class" callout

People who sign up at Ascension get a link to the Policies page and then can't find the
Venmo link. `pay-block.html` puts a large "Pay with Venmo / Pay with Apple Pay" card at
the very top of the page, before any policy text, with full-width buttons on phones.

Previews: [desktop](preview-desktop.png), [phone](preview-phone.png).

## Install (about 5 minutes)

1. WordPress → Pages → Policies → Edit.
2. Click above the first block, add a **Custom HTML** block, and paste all of `pay-block.html`.
   The Venmo button already uses the page's current link, `https://account.venmo.com/u/Peter-Nikolaidis`.
3. Nothing to fill in: the Apple Cash address (your iMessage email) is already in the block,
   stored reversed in `data-u` / `data-d` and assembled only on tap (see below).
4. In the existing "Acceptable forms of payment" sentence, remove the links on
   "Cash app (Square)" and "ApplePay Cash". They go to `cash.app/` and `apple.com/apple-cash/`,
   which are the companies' home pages, not to you.
5. Update, then open the page on your iPhone and tap both buttons to check them.

### Why Apple Cash isn't a normal link

Apple Cash has no public "pay me" web page. Apple documents sending only through
Messages, Wallet, or Tap to Cash (https://support.apple.com/105013). The button opens a Messages
thread to `pay@` your domain, a disposable Fastmail alias added to your Apple Account
and ticked in Messages → Send & Receive. If it starts getting spam, delete it in Fastmail
and Apple, add a new one the same way, and update `data-u`. The payer taps + then Apple Cash. On a computer it may do
nothing useful, so tapping it also shows the address below the buttons for sending from Wallet.

The address is deliberately never in the page source. It sits reversed in two data attributes
and a few lines of JavaScript put it together only when someone taps the button, so scrapers
that read pages don't collect it. Your phone number is not used anywhere.
To change it, reverse the name and domain and update `data-u` and `data-d`.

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
