# Items

The item catalogue is the list of products you keep in the house. Stock,
recipes, order suggestions and the journal all point back to it.

## Creating an item

Three ways, fastest first:

1. **Scan a barcode.** [Scanning](Scanning) an unknown EAN offers to create the
   item; name, pack size and picture come from Open Food Facts when the product
   is known there.
2. **Import from Picnic** (*Items → Picnic import*). Two sources: *Recent
   deliveries* takes products from your last ten Picnic deliveries; *Favourites*
   lists everything your household buys at Picnic, grouped by aisle. Picture,
   pack size, product data and the Picnic link come attached. Items you already
   have are marked and never imported twice. The quickest way to fill an empty
   catalogue. Items are fetched one after another with a short pause, so a
   large selection (say, all favourites) takes a few minutes; a progress bar
   shows how far it got and **Stop** ends it after the current item. If Picnic
   refuses because of too many requests, or the Picnic login has expired, the
   import stops straight away — start it again later, items already imported
   are skipped. Items Picnic could not supply product data for are listed at
   the end; fetch the data later on the item's page.
3. **By hand** (*+ New item*).

## The fields

| Field | What it is for |
| --- | --- |
| **Name** | The only required field. |
| **EAN / barcode** | What the scanner matches on. *Look up* fetches details from Open Food Facts. |
| **Pack size + unit** | 500 g, 0.7 l, 6 pcs. Recipes use this to work out how many packs a quantity needs — without it, cookability cannot be checked. |
| **Minimum stock** | Below this, the item appears in [order suggestions](Ordering). `0` means never suggest. |
| **Default location** | Where quick corrections and stocktake surpluses are booked. |
| **Tags** | Free labels, used as filters in the item list and stocktake. |
| **Brand, country of origin, organic** | Taken over from Picnic on import, editable by hand. Picnic only states the country of origin for fresh produce. |
| **Picnic link** | The product ID used for ordering and for matching deliveries. |
| **Picture** | Uploaded, or taken automatically from Open Food Facts or Picnic. |

Units are stored as you chose them and only their **label** is translated: an
item saved as *pieces* shows as `pcs` in English and `stuks` in Dutch, but the
stored value never changes. Switching the interface language never rewrites your
data.

## The Picnic link

Two ways to set it:

- **Search** — type a term and pick the product. Bear in mind that Picnic's
  search does not accept EANs; search by name.
- **Enter the ID directly**, e.g. `s1027848`, if you already know it.

A product can exist in Picnic's catalogue under several IDs, and IDs sometimes
disappear. If an order lands nowhere, see [Ordering](Ordering#nothing-arrived).

## Product data from Picnic

For linked items the item page shows a small box with brand, country of origin,
an *Organic* badge, Picnic's current **unit price** (e.g. `€2.99/kg`) and, folded
away, the **nutrition table**. The unit price is fetched live and never stored —
it moves with the price. *Update data from Picnic* fetches brand, origin,
organic flag and nutrition again and overwrites the stored values; use it for
items created before this existed.

Organic means Picnic shows an organic seal on the product (*Bio*, *Demeter* …).
A name like "Bio Salatgurke" alone does not count.

## Into the Picnic basket

**🛒 +1** puts one pack of the item into your Picnic basket and shows how many
are already in it. It is on the item page, on the [Offers](Offers) page and — on
tablets and larger screens — in every row of the item list. Proviant checks the
basket afterwards and tells you if Picnic did not take it.

## Filters in the item list

Besides search and tags, two switches narrow the list: **Without default
location** (also counts items whose location was retired) and **On offer**. They
combine with each other and live in the address, so a bookmark keeps them.

## Tags

Item tags are a separate pool from recipe tags — the same word can exist in both
without them being related. Type a tag and press Enter, or pick one of the
suggestions below the field.

## Stock on the item page

Every item page lists all batches of that item **across all locations**, grouped
by location, with the same controls as the storage location view: quick +/−,
edit quantity and date, move to another location.

## Deleting

Deleting an item deletes its stock with it, and asks first. The
[Journal](Journal) keeps its entries: they stay readable under the name the item
had, only greyed out and no longer clickable.
