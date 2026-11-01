# Recipes

Recipes are the point where stock becomes useful: the app can tell you what you
could cook right now, and put the rest on the shopping list.

## Ingredients: linked or free text

Each ingredient is either

- **linked to items** from the catalogue — then its availability can be checked
  and it can be ordered, or
- **free text** ("salt", "a pinch of love") — shown but never checked.

An ingredient may accept **several alternative items**. Link three brands of
eggs to one ingredient and their stock is added together; whichever you happen
to have counts. Use *+ Alternative item* to add more.

## Is it cookable?

For every linked ingredient with an amount, Proviant compares what the recipe
needs against what you have, converting within the metric families (g ↔ kg,
ml ↔ l). If everything is covered, the recipe carries a green **cookable**
badge in the list and on its page.

Ingredients it cannot judge are shown as such rather than silently assumed:

- *Stock cannot be checked (unit)* — the recipe asks for grams, the item is
  counted in pieces. No sensible conversion exists.
- ingredients without an amount, or without a linked item.

## Servings

The − and + buttons above the ingredient list scale every quantity, starting
at **3 servings** regardless of what the recipe was originally written for.
The base recipe is noted next to it, so you can always see what the original
was. Scaling also changes what the shopping button will order, and what the
cost block below shows.

## Cost

Every recipe shows two totals, each with a per-serving figure:

- **To buy** — only what your stock does not already cover, at the current
  serving count. This is what the recipe would actually cost you today.
- **All ingredients** — the same recipe as if the pantry were empty. Handy for
  comparing recipes on their own terms, independent of what you happen to have
  in stock.

Both are already at discounted prices where a Picnic offer is running, with
the amount saved broken out underneath as its own line. Both draw on the same
price cache as [Ordering](Ordering) — see there for how a bulk lookup is not
possible and why prices can be a day old. Opening a recipe tops up that
recipe's own stale prices automatically, the same way the order page does for
its suggestions. The recipe list, by contrast, only ever reads what is
already cached — it does not trigger fetches of its own, so prices there
catch up only once you have opened that specific recipe (the order page's
top-up will not help unless the ingredient also happens to be a low-stock
suggestion there).

An ingredient with no linked item, or no cached price yet, does not silently
drop out of the total: both the total and the per-serving figure are shown as
a lower bound, *from €…*, and the ingredients it could not price are named
underneath.

The recipe list shows the same idea in short form: *approx. €…/serving*,
wrapped as *from approx. €…/serving* whenever it is a lower bound rather than
the full picture. That tile figure is calculated at the recipe's **own**
serving count, not at the 3 the detail page starts with — so it lines up with
the serving count printed beside it, and it is not distorted by rounding a
twelve-serving cake down to three. Because the list never fetches prices
itself, it also names how old they are: *Prices as of …*, taken from the
oldest price on the page.

## Missing ingredients into the basket

The button under the ingredients puts everything missing into your Picnic
basket, rounded up to whole packs — if a recipe needs 300 g and the pack is
500 g, one pack is ordered.

Ingredients without a Picnic link cannot be ordered; the button counts only
those that can, and says so when the remainder cannot be helped.

## Suggestions

*Suggestion* rolls a random recipe. Anything cooked in the last **14 days** is
skipped, and cookable recipes are slightly preferred. Filter by tag first if you
are in the mood for something specific.

If everything has been cooked recently, the cooldown is relaxed for that one
roll rather than leaving you with nothing — the page says so when it happens.

**Cooked today** on a recipe (or *Let's cook this* on a suggestion) records the
date. That is the only thing feeding the cooldown, so it is worth pressing.

## Importing from Picnic

*Recipes → Picnic import* has three tabs: **Picnic recipes** (Picnic's recipe
pages), **Saved** (recipes you saved in the Picnic app) and **My own** (recipes
you created there). A recipe arrives with servings, ingredient amounts and
steps.

- Amounts always match the recipe's **default servings**. Picnic otherwise
  shows a recipe for whatever number of servings you last picked in the app.
- An ingredient whose Picnic product is already one of your items is **linked**
  straight away and counts towards *cookable*; the others arrive as free text —
  link them afterwards.
- **Pantry staples** Picnic does not preselect (salt, pepper, oil, onions …) are
  imported too and named once more at the end of the method under *Aus dem
  Vorrat* ("from the pantry").
- Variations Picnic offers alongside a recipe (say, a vegan swap) are not
  imported.

**Import all** (above the list) imports every recipe shown that you don't have
yet — use the search box first to import only some of them. Recipes are fetched
one after another with a short pause, so a long list takes a while (roughly
3–4 seconds per recipe); a progress bar shows how far it got, and **Stop** ends
it after the current recipe. Recipes that already exist are skipped, so running
it again simply carries on. If Picnic refuses because of too many requests, or
the Picnic login has expired, the import stops straight away instead of
retrying — wait a little and start it again.

Recipes imported before this change keep their amounts; if one looks off, adjust
it by hand. Recipe images are not accessible through Picnic's interface and are
therefore not imported — add a photo of your own via *Edit* if you like.

## Deleting a recipe

**Delete recipe** sits at the top of a recipe's page, next to *Edit*. It asks
once more before anything happens; deleting removes the recipe together with its
ingredients and photo, and it disappears from the weekly plan. Your items and
stock are not touched.
