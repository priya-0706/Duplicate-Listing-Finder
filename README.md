# Duplicate Listing Finder

Groups marketplace listings of the **same product** even when sellers write titles differently
(typos, extra words, details in `details` instead of the title), while keeping look-alike products
(Pro vs non-Pro, 128GB vs 256GB, renewed vs new, pack of 2) **apart**.

## Run

```bash
pip install -r requirements.txt
python -m dupfinder listings.csv -o groups.csv        # writes groups.csv + groups_detail.csv
python -m pytest -q tests                             # 6 tests
```

* `groups.csv`: required deliverable: `id,group_id` (one row per listing, singletons get their own id)
* `groups_detail.csv`: extra: per-listing confidence, reason, group size, parsed model and attributes
* `--ignore-colour`: optional: treat colour variants as one product (see "Decisions")

## Result on the 500 listings

| Metric | Value |
|---|---|
| Distinct products found | **191** |
| Groups with more than one listing | **131** (covering 440 listings) |
| Listings with no duplicate | 60 |
| Largest group | 6 listings |
| Mean confidence / high-confidence share | 0.98 / 100% |
| Listings needing manual review | 0 |
| Typos auto-repaired | 14 |
| Price spread inside groups (not used for matching) | median 1.11x, max 1.22x |

## How it works (and why)

Plain fuzzy text similarity fails here: `"Nexa P7 Pro 6GB/128GB"` and `"Nexa P7 6GB/128GB"` are
97% similar as strings but are different products, while `"Smartphoen NEXAA P8 - 8gb + 256gb"` and
`"P8 5G Smartphone (8GB RAM, 256GB Storage)"` look different but are the same. So the matcher works
on **structured attributes** instead of string distance:

1. **Clean** (`textutil.py`, `config.py`): fold case/emoji, remove marketing noise
   (`100% Genuine`, `asli product, sealed`, `Latest 2026 Model`, `with 1 Year Warranty`, ...).
   Title and `details` are merged, so a colour in `details` counts the same as one in the title.
2. **Extract attributes** (`extract.py`): condition (new/refurbished), pack size, RAM/storage,
   mAh, watts, volume (`1L` = `1000ml`), mm, UK size, colour (`Rose Gold` = `Pink Gold`, `Gray` = `Grey`).
   Remaining words minus product-type words (smartphone, earbuds, ...) form the **model signature**
   (`{note, 11, pro}`). Variant words such as *Pro, Lite, Max, Slim* are deliberately kept.
3. **Repair typos from the data itself**: `Kairoa`/`Nexaa` -> brand; a rare spelling within edit
   distance 1 of a >=2x more common one is corrected (`Smartphoen`, `Botle`, `Earbudss`). Short
   tokens and tokens with digits are never touched, so `P7`/`P8` and `M200`/`M300` stay apart.
4. **Cluster** (`cluster.py`): block by `(brand, model signature)`; listings with identical
   attributes are the same product. A listing that merely **omits** an attribute may join a group it
   does not contradict, but never chains two real variants together. If it fits several groups,
   price breaks the tie only when one group is clearly closest; otherwise it stays separate and is
   flagged (a false merge is as bad as a missed duplicate).
5. **Report** (`pipeline.py`): products, duplicate groups, per-listing confidence
   (0.98 exact, 0.85 omitted attribute with one fit, 0.60 resolved by price, 0.40 ambiguous),
   price-spread sanity check, and sensitivity to the colour decision.

## Decisions and honest limitations

* **Colour is part of product identity** (a Black and a Blue phone are different SKUs to compare
  prices on). Evidence: with colour kept, group sizes form a clean 1-6 distribution; ignoring colour
  gives a long tail up to 14 and only 92 products. The CLI prints the other count as a sensitivity
  check and `--ignore-colour` flips it.
* **Price is a sanity check, not a matching key**: sellers' prices vary about +-10% for the same
  product, and colour variants cost the same, so price cannot define identity.
  All groups stay within 1.22x.
* On this file every listing had a complete attribute set, so the "omitted attribute" path is not
  exercised by the data; it is covered by unit tests for real-world, messier data.
* No labelled ground truth was provided, so "confidence" measures how the grouping was derived, not a
  measured precision. I verified with price coherence, group-size shape, and tests of look-alike pairs.
* Product-type words and colour names live in `config.py`; a new category may need entries there.

## Design note: 20M listings, +100k per day

* **Never compare all pairs.** 20M x 20M is impossible. Block on `(brand, model signature)` (or a
  hashed key of it); work per block is tiny, and blocks shard cleanly across workers (partition by brand hash).
* **Incremental matching for the 100k/day.** Keep an index `product_key -> group_id`. A new listing is
  parsed, looked up, and attached in O(1). Only listings that do not resolve go to a slower path
  (fuzzy lookup within the block, then review). No daily full re-cluster.
* **Learn the vocabulary instead of hand-writing it.** Product-type words, colour names, and typo maps
  come from mining the catalogue (token frequency per category), refreshed weekly. For listings
  the rules cannot parse, use a small model (embeddings / ANN search, e.g. within a block) as a
  *candidate generator*, never as the final decision on look-alikes.
* **Confidence-based routing.** High-confidence matches auto-apply; ambiguous ones (confidence <0.6) go
  to a review queue or a stricter model. Sample auto-merges for audit and track precision/recall on a
  labelled set so rule changes are tested before release.
* **Make merges reversible.** Store group membership as events with the rule/version that made them,
  so a bad rule can be rolled back or re-run for just the affected blocks. Prefer splitting a
  doubtful group over merging.
* **Monitoring.** Alert on drift: a sudden rise in singletons, huge groups, price spread > 2x
  inside a group, or new unseen tokens (new brands/models, new seller spam phrases).
