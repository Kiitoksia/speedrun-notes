# Persona 5 Royal: Washing Sooty armor at the laundromat

What each Sooty armor turns into at the laundromat, how the game decides between the good result and the "Old"
one, and the odds for a typical wash (two Sooty Ghastly Gear and one Sooty Heavy Armor).

*PC version (Steam). Static analysis of the decompiled laundromat field script (`FSCR7000_009_030`), the laundry
event scripts (`E760_900`, `E761_301`) and the flow `RND` command in `P5R.exe`, December 2026. The odds match what
runners see (mostly two Succubus Pajamas, Duke's Coat varying, sometimes one Old Pajamas). They haven't been
counted over many washes.*

## In plain terms

You can wash up to 4 Sooty items at once. Each one comes out as either its **good** armor or its **Old** version.

- **1 or 2 items:** every item comes out good. Guaranteed.
- **3 or 4 items:** the game picks **2 lucky items at random** before the wash. Lucky items come out good. Every
  other item gets a **25%** chance at the good result.
  - With 3 items, each item is good **75%** of the time.
  - With 4 items, each item is good **62.5%** of the time.
- **The order you pick items in doesn't matter.** Every position is equally likely to be lucky, so picking an item
  first doesn't protect it.

**Two Sooty Ghastly Gear + one Sooty Heavy Armor:**

| Result | Chance |
|---|---|
| 2× Succubus Pajamas + Duke's Coat | 25% |
| 2× Succubus Pajamas + Old Duke's Coat | 25% |
| 1 Succubus Pajamas, 1 Old Pajamas + Duke's Coat | 50% |
| 2× Old Pajamas | impossible |

So you get two Succubus Pajamas 50% of the time, Duke's Coat 75% of the time, and always at least one Succubus
Pajamas. **To guarantee Duke's Coat, wash at most 2 items in one go** (for example Heavy Armor and one Ghastly Gear),
then wash the rest separately.

The rest of this page is the technical detail.

## 1. What each item becomes

| Sooty item | Good result | Old result |
|---|---|---|
| Sooty Ghastly Gear | Succubus Pajamas | Old Pajamas |
| Sooty Ladies' Armor | Angel's Cape | Old Angels' Cape |
| Sooty Boots | Cat Knight's Collar | Old Cat Collar |
| Sooty Heavy Armor | Duke's Coat | Old Duke's Coat |
| Sooty Yorishiro | Shikigami Dress | Old Ghastly Dress |
| Sooty Elder's Armor | Mythical Scarf | Old Mythical Scarf |
| Sooty Cheongsam | Fairy Cheongsam | Old Cheongsam |
| Sooty Man's Armor | Dishonored Haori | Old Haori |
| Sooty Cat's Armor | Nekomata Coat | Old Coat |
| Sooty Ogress' Gear | Fiery Apron | Old Fiery Apron |
| Sooty Wolf's Coat | Royal Holy Shroud | Old Shroud |
| Sooty Divine Armor | Arcane Robe | Old Robe |
| Sooty Snakeskin | Snakeskin Scarf | Old Snakeskin Scarf |
| Sooty Astro Armor | Lil Devil Undershirt | Old Undershirt |
| Sooty Feather Coat | Shocking Scarf | Old Shocking Scarf |
| Sooty Black Armor | Ghillie Vest | Old Ghillie Vest |
| Sooty Spotted Fur | Leopard Print Vest | Old Vest |
| Sooty Horn | Pure Collar | Old Pure Collar |
| Sooty Grifter's Garb | Divine Black Tights | Old Tights |
| Sooty Lion's Mane | Wild Lion Scarf | Old Wild Lion Scarf |
| Sooty Monkey Fur | Primate Vest | Old Primate Vest |
| Sooty Regalia | Khamrai Tao | Old Khamrai Tao |
| Sooty Rogue's Garb | Sinful Bikini | Old Sinful Bikini |
| Sooty Bolt Armor | Lucky Underwear | Old Underwear |
| Sooty Gilded Collar | Bottomless Scarf | Old Infinity Scarf |
| Sooty Dancer's Garb | Death's Black Tights | Old Black Tights |
| Sooty Dark Armor | Lovely Witch's Robe | Old Witch's Robe |
| Sooty Scale Armor | Dragon Scale Scarf | Old Scale Scarf |

The script also lists three unused RESERVE entries (armor 240–242).

## 2. Where the mapping lives

The washing machine (`CHK_WASHING_MACHINE` in `FHIT_009_002_00`) runs the field script `FSCR7000_009_030`.

- `SUB_TradeItemName_Set` lists the 31 accepted items in order: armor 14 (Sooty Ghastly Gear), then armor
  213–242 (Sooty Ladies' Armor … Sooty Scale Armor, then the three RESERVE entries). An item's position in this
  list is its index (0–30).
- `SUB_TradeItemCnv_00` turns each washed item into a result number: **index + 1** if the item comes out good,
  **index + 50** if not. The four results go into counters 42–45.
- The laundry event script (`E760_900`, procedure `laundry_item_get_window`; `E761_301` has an identical copy)
  reads counters 42–45 back and turns each result number into an armor item with a long if/else chain. That chain
  is the table in section 1. All 8 copies of it (4 slots in each of the 2 events) are identical.

The chain also has an entry for result 40 (armor 212). No item can produce 40, so it's never used.

`SUB_ItemChange_LotStart` and `SUB_GetItem_TagSet` compute a different random armor id. That value only fills a
message variable; it isn't what you receive.

## 3. How good or Old is decided

Items are washed in the order you picked them (slots 1–4, filled at selection time). `SUB_SENTAKU_SAIKORO` runs
once per item:

1. **First item only:** pick two different "lucky" slots.
   - 1 or 2 items: slots 1 and 2.
   - 3 items: two different values from `RND(2)`.
   - 4 items: two different values from `RND(3)`.
2. **Every item:** if its slot is one of the lucky two, it's good. Otherwise roll `RND(99)`; 0–24 is good.

The flow `RND(n)` command in `P5R.exe` returns `rand % (n + 1)`, so `RND(2)` is 0–2, `RND(3)` is 0–3 and
`RND(99)` is 0–99. That makes every pair of slots equally likely to be lucky, and the fallback exactly 25%.

The two lucky slots are only picked on the first item and are read again on the later ones. This works because
flow script locals belong to the script, not to one procedure call, so they keep their value between calls.
The observed results back this up: if they were reset, two Succubus Pajamas would only happen 25% of the time.

Odds per item:

- 3 items: 2/3 lucky + 1/3 × 25% = **75%**
- 4 items: 1/2 lucky + 1/2 × 25% = **62.5%**

The script also contains `SUB_SENTAKU_A2saikoro`, an alternative that always favours the first slots and changes
with flags 2064–2066. Nothing calls it, so it has no effect.
