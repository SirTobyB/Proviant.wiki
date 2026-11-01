# Offers

**Offers** (in the sidebar, and on phones via the *Current offers* button on the
order page) lists every item of yours that is on offer at Picnic right now.
Items below their minimum stock come first — that is where an offer helps most —
then the bigger discounts.

## One way of showing every offer

Picnic words its offers in many ways: *20% Rabatt*, *jetzt 2.22€*, *2 für
4.99€*, *2+1 gratis*, *-50% auf 2. Artikel*. Proviant turns all of them into the
same form so they can be compared at a glance:

> **On offer:** €2.50 each instead of €3.29 · when buying 2 (−24 %)

The *when buying n* part only appears for multi-buy offers. Picnic's own wording
stays visible underneath. A wording Proviant cannot read safely is left out
rather than guessed — the item then simply shows no offer.

## Where offers show up

- the **Offers** page, with a 🛒 +1 button per item,
- a green **Offer −n %** badge in the [item list](Items), plus the *On offer*
  filter,
- a box at the top of the **item page**,
- the [order suggestions](Ordering), recipe costs and the meal plan, which count
  multi-buy offers only for full bundles.

## How fresh it is

Picnic's offers page plus each of its offer groups takes a few dozen requests —
more than ten seconds. Proviant therefore keeps the result for an hour and
refreshes it in the background while still showing the previous state; only the
very first visit after a restart waits for it. The item page always asks Picnic
directly for that one product.

Known limit: the same product sometimes exists under several Picnic IDs. An
offer on a different ID than the one your item is linked to is not recognised.
