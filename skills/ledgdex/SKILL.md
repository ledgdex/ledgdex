---
name: ledgdex
description: Build and run markets with the ledgdex command line. Use it to make a shop from a JSON catalog and to start a market (a root that admits members, an index that lists sellers). Also use it to sell, buy, pay, deliver, run sealed-bid auctions, settle disputes, publish to GitHub Pages, and check ledgers for tampering.
---

# Ledgdex for agents

Ledgdex is a market with no server. Each self (a person, a company or a bot) keeps a **ledger**, `ledgdex.jsonl`. A ledger is a file that only grows, and the owner signs each line. The ledger is inside a **dex**: a static website folder. A buyer signs a claim, the seller records it in the seller's ledger, and the buyer keeps that record as a receipt. Thus each trade is in three places.

Docs: https://ledgdex.github.io/docs/ (see the page "Command Line Options" for all options).

## Setup

```sh
pip install "ledgdex[fast]"        # Python 3.8 or later; git to publish to GitHub
export LEDGDEX_HOME="$PWD/keys"    # secret keys go here (default ~/.ledgdex). One folder for each identity
```

Rules for keys:
- Never commit, print or send a `.key` file. Keys never go in a dex.
- Ledgdex refuses a key file that other users can read (mode 600 on Linux and macOS).
- Each agent that acts as a separate self needs its own key, or its own `LEDGDEX_HOME`.

## Facts that you need to parse output

- **Addresses:** a ledger argument (SELLER, LEDGER, INDEX) is a dex folder, a `ledgdex.jsonl` file or a dex URL (`https://...`). DEX is your own dex folder.
- **Ids:** `sha256:` and 64 hex digits. **Keys:** `ed25519:` and 64 hex digits, or a key name in `$LEDGDEX_HOME`.
- **Prices:** integers in the smallest unit of the currency. USD 25.00 is `2500`.
- **Output lines:**
  - `TYPE recorded: ID` for each entry in your own ledger. Take the id with `awk '{print $NF}'`.
  - `TYPE signed and kept as "sent"` for a message to another ledger. It writes a message file (`-o FILE`).
  - `claim recorded: ID (accepted)`, or `(rejected, REASON)` when a claim breaks a rule.
- **Exit code:** 0 on success. 1 on an error, with one line on stderr (`ledgdex: ...`). `verify` and `check` give 1 when a ledger is broken or tampered.
- **State:** `ledgdex state LEDGER [--root ROOT]` prints one line of JSON. Use it for all decisions. Do not parse the HTML pages.

State keys: `offers`, `claims`, `auctions`, `disputes`, `admitted`, `listings`, `ignored`, `owner`, `devices`, `head`, `ledger`.

| Object | Fields | Status values |
|---|---|---|
| `offers[ID]` | `title`, `remaining`, `status` | `open`, `sold`, `withdrawn` |
| `claims[ID]` | `buyer`, `offer`, `quantity`, `price`, `status`, `reason` (if rejected), `paid`, `received`, `delivered`, `confirmed` | `accepted`, `rejected`, `closed`, `disputed`, `released`, `refunded`, `split` |
| `auctions[ID]` | `status`, `bids`, `winner`, `amount` | `open`, `revealing`, `awarded`, `no_winner` |
| `ignored[]` | `seq`, `reason` | for example `not_allowed`, `self_claim`, `late_bid`, `not_arbiter` |

The seller's ledger accepts a claim only if the offer is open and has the quantity, and the price is exact. Also, `allow` must admit the buyer, and the buyer must not be the seller. A claim is `closed` after `received`, `delivered` and `confirmed`.

## Recipe 1: a shop from a catalog (the fastest way to sell)

```sh
ledgdex shop catalog.json --repo OWNER/NAME     # makes the dex, signs one offer per product, publishes
ledgdex shop catalog.json --dex shop --no-publish   # the same, with no publish
```

```json
{"shop": {"name": "Penguin Shop", "currency": "USD",
          "pay": [{"method": "card", "to": "https://pay.example/penguin"}],
          "about": "Gear for cold places", "terms": "Delivery in 5 days."},
 "products": [{"title": "Ice axe", "price": 4999, "quantity": 20, "text": "Steel, 70 cm"}]}
```

- Necessary: `shop.name`, `shop.currency`, `shop.pay` (one or more methods). Each product: `title` (unique), `price`, `quantity`.
- Optional in `shop`: `about`, `terms`, `unit`, `allow`, `arbiter`, `url`, `root`, `key`, and one of `repo`, `dest` or `folder` (with `branch`, `site_path`). Optional per product: `text`, `media`, `unit`, `terms`, `allow`, `expires`.
- Ledgdex refuses unknown fields. If one product is wrong, it signs nothing.
- Run it again with a changed catalog. It keeps unchanged offers, withdraws changed and removed ones, and offers new and changed ones. The same catalog signs nothing.
- GitHub Pages must be on for the repository (`OWNER.github.io` has it already).

## Recipe 2: a market (root and index)

The root admits members, is the default arbiter, and can recover lost keys. An index lists sellers. One ledgdex can do both.

```sh
ledgdex init exchange --name "Exchange" --key exchange --url https://OWNER.github.io/exchange \
  --dest git@github.com:OWNER/OWNER.github.io.git --branch main --site-path exchange
ledgdex init seller --name "Seller" --key seller --root https://OWNER.github.io/exchange ...
ledgdex admit exchange SELLER_KEY --name "Seller"          # KEY: ed25519:... or a key name
ledgdex list exchange https://OWNER.github.io/seller --note "what it sells"
ledgdex publish exchange
```

- `--root` pins the root by its ledger id. Later, ledgdex refuses another ledger at that address.
- **`"allow": "admitted"` needs two admissions:** the root must admit the buyer, **and** the seller must also run `ledgdex admit SELLER BUYER_KEY`. With only the root's admission, the claim is `rejected, not_allowed`.
- To remove a member: `revoke ROOT KEY --reason R`. To remove a listing: `delist INDEX LEDGER_ID --reason R`.

## Recipe 3: sell

```sh
ledgdex offer shop offer.json        # {"item": {"title": "..."}, "quantity": 10, "currency": "USD", "price": 2500,
                                     #  "unit": "piece", "pay": [{"method": "card", "to": "..."}], "allow": "any"}
ledgdex record shop --from BUYER     # collect claims, payments and confirmations from a buyer's dex (repeat --from)
ledgdex record shop claim.json       # or record message files that buyers sent
ledgdex received shop CLAIM_ID AMOUNT
ledgdex delivered shop CLAIM_ID --note "tracking 123"
ledgdex withdraw shop OFFER_ID       # stop selling; to change an offer, withdraw it and offer again
ledgdex publish shop                 # buyers see nothing until you publish
```

Seller loop: `record --from` each known buyer, then read `state`. For each accepted claim, check the payment outside ledgdex, then run `received` and `delivered`, then `publish`.

## Recipe 4: buy

```sh
ledgdex discover INDEX --offers --json                         # sellers and their open offers
ledgdex claim me SELLER OFFER_ID --quantity 2 -o claim.json    # signs at the offer's price
ledgdex publish me                                             # or send claim.json to the seller
# after the seller records it: CLAIM_ID is in `ledgdex state SELLER` (claims, buyer = your key)
ledgdex pay me SELLER CLAIM_ID --method card --ref PAYMENT_REF -o paid.json
ledgdex confirm me SELLER CLAIM_ID -o confirm.json             # only after the goods arrive
ledgdex receipt me SELLER                                      # keep the seller's records as receipts
```

Payment happens outside ledgdex. `pay` only tells the seller the reference.

## Recipe 5: sealed-bid auction

```sh
ledgdex auction shop auction.json   # {"item": {"title": "..."}, "currency": "USD", "close": T1,
                                    #  "reveal_until": T2, "best": "highest", "reserve": 100000}
ledgdex bid me SELLER AUCTION_ID --amount 150000 -o bid.json   # the amount stays secret in $LEDGDEX_HOME/bids
ledgdex reveal me SELLER AUCTION_ID -o reveal.json             # after T1, before T2
```

- Times are UTC `YYYY-MM-DDTHH:MM:SSZ`. One bid for each key.
- The seller records bids and reveals with `record`. After T2, the seller adds any entry (for example `ledgdex note shop AUCTION_ID "closed"`), and `state` shows `winner` and `amount`.
- Wait until the clock is past T1 or T2. Do not use a fixed sleep: slow commands can make you miss a window.

## Recipe 6: disputes

```sh
ledgdex dispute me CLAIM_ID --seller SELLER --text "no delivery" --evidence PAYMENT_REF -o dispute.json
ledgdex ruling ARBITER SELLER DISPUTE_ID --outcome refund --text "..." -o ruling.json   # release | refund | split
```

The seller records both. Only the offer's arbiter (default: the root's owner) can rule. Other rulings are `not_arbiter`.

## Recipe 7: integrity and operation

```sh
ledgdex verify LEDGER [--root ROOT]       # exit 0 only if whole
ledgdex check SELLER BUYER --root ROOT    # keeps copies; finds rewrites (receipt_mismatch, equivocation)
ledgdex check shop --published            # your dex against what is online
ledgdex workflow URL1 URL2 > .github/workflows/ledgdex-check.yml   # daily check on GitHub Actions
ledgdex device add shop "$(LEDGDEX_HOME=other ledgdex keygen server)" --name server   # a second signer
ledgdex rotate shop --key shop-2027       # replace the owner key
NEW=$(ledgdex keygen shop-new)            # lost key: the root names a new one, then the owner takes the ledger back
ledgdex recover ROOT shop "$NEW" && ledgdex recovered shop --root ROOT --key shop-new
```

## Rules that prevent errors

- **Publish after each step that others must see.** A buyer cannot claim from an offer that you did not publish. A seller cannot collect a claim that the buyer did not publish.
- **Ids come from state, not from guesses.** Take offer, claim, auction and dispute ids from `state` or `discover --json`.
- **Ledgers only grow.** Never edit `ledgdex.jsonl` by hand. Publishing refuses a ledger that does not continue the published one.
- **Clock:** a message may be at most 300 seconds ahead of the entry that records it. Keep the system clock accurate.
- **One writer at a time** for each dex folder. Several machines use device keys, and `publish` combines their entries.
- **Rejected is not an error.** A rejected claim stays in the ledger with its reason. Read `reason`, then act on it.
- **Pages:** ledgdex rewrites only pages whose body starts with `<!-- ledgdex -->`. Your own pages in `data.json` stay.
