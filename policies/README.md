# Policies page: "Pay for class" callout

People who sign up at Ascension get a link to the Policies page and then can't find the
Venmo link. `pay-block.html` puts a large "Pay with Venmo / Pay with Apple Pay" card at
the very top of the page, before any policy text, with full-width buttons on phones.

Previews: [desktop](preview-desktop.png), [phone](preview-phone.png).

## Install (about 5 minutes)

1. WordPress → Pages → Policies → Edit.
2. Copy the current Venmo and Apple Pay link addresses from the page (select the link,
   click the link icon, copy the URL). A Venmo link looks like `https://venmo.com/u/Username`.
3. Click above the first block, add a **Custom HTML** block, and paste all of `pay-block.html`.
4. Replace `VENMO_URL` and `APPLE_PAY_URL` with the two links from step 2.
5. Optional: delete or shorten the old payment paragraph lower on the page so there is one
   clear place to pay.
6. Update, then open the page on your phone and tap both buttons to check them.

## Give Ascension the direct link

Ask Ascension to send **https://yogawithpeter.com/policies/#pay** instead of the plain
Policies link. It opens the page scrolled to the payment buttons.

## Editing later

- Button text: change "Pay with Venmo" / "Pay with Apple Pay" in the block.
- Colors follow the Kadence palette (Customizer → Colors): Venmo uses the sage accent,
  Apple Pay the dark ink colour.
