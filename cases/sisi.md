[← Karol Wyszczelski](../README.md)

# SISI

I built SISI’s ordering system from scratch with AI assistance. Guests order from their phones and the restaurant handles those orders in its staff panel and Dotykačka POS. The engineering problem was to carry the contents of a configured basket and its payment status across those systems so staff could avoid entering the order into the till by hand. As of December 2026, the restaurant had used the system for over a year, based on my account as the builder.

## From checkout to the till

The system uses React and Next.js for the menu, checkout and staff views, TypeScript for the application and integrations, and Supabase/PostgreSQL for orders and payment state. Next.js server routes handle order creation, payment callbacks and the POS handoff. At checkout, the server calculates the order subtotal from the items and configured extras and packaging rules.

An online payment starts in a pending state. When Przelewy24 calls back, the server verifies the transaction with the gateway and matches the payment session and amount to the stored order. A successful update marks the order paid and starts the operations handoff. The callback also recognises a matching payment that has already been recorded, so that repeated notification does not start a second handoff through that path. The POS dispatch route separately checks that an online order is eligible to send.

## Keeping item changes attached to the right dish

A guest adds two BBQ cheeseburgers for collection, removes onion from one and adds bacon to the other. The basket and staff view keep the changes with each burger. The server-side adapter maps menu items to Dotykačka products and converts each preparation into a POS line. It groups identical preparations by product, unit price, changes and extras. Different preparations remain separate, and paid extras reference the matching item number.

In a documented test of the mapping, 22 POS lines became five while the order total stayed the same. That test measured the generated lines for one sample order.

## Evidence

The public walkthrough shows the menu and basket, a test order in the staff dashboard and a sample of the data passed to the POS. Payment and POS submission are simulated in the dashboard walkthrough. The physical printer and live POS receipt were outside the verification.

[Open the SISI walkthrough](https://www.customstudio.pl/en/case-study/sisi) · [Visit the restaurant’s public site](https://www.sisiciechanow.pl/)
