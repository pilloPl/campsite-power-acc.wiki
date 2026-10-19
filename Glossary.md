# System glossary — the words you'll meet in the console and the code

> Internal reference for support, onboarding and back office. These are the terms the system
> uses on screen and in the code. People have been using them for years, so please stick to them
> in tickets and handover notes.

| Term (code / UI) | PL | What it means in the system |
|---|---|---|
| pedestal | słupek | the metered post on a pitch with CEE sockets; talks to the backend over a link |
| socket | gniazdo | one power outlet in a pedestal, assigned to a pitch |
| supply session | sesja poboru | one guest "plugging in": from power start to stop |
| consumption record | rekord zużycia | a priced session — kWh, tariff, cost |
| tariff | taryfa | electricity price list with restrictions (time of day, day, kWh thresholds) |
| power budget | budżet mocy | the power limit of a campsite section that must not be exceeded |
| camping card (RFID) | karta kempingowa | the guest card tapped at a socket to authorize supply |
| **house card** | karta domowa | a campsite card that **skips part of the checks** (e.g. the power budget) — used by staff |
| welcome card | karta powitalna | a card from a pool handed to new guests |
| QR payment | płatność QR | authorization through the app instead of a card |
| issuer | wydawca kart | partner issuing cards; exchanges cards and records with the network |
| acceptance agreement | umowa akceptacji | agreement that an issuer's cards work at given campsites |
| group tree (SITE / ISSUER / STAFF) | drzewo grup | three separate hierarchies: campsites, issuers, staff |
| market (HR/IT/FR/ES) | rynek | country used for reporting and billing (HR, IT, FR, ES) |
| ERP billing | rozliczenie ERP | export of billing lines to the accounting system |
| link (3 generations) | łącze słupka | pedestal↔backend protocol; three incompatible versions exist |

## A few phrases support uses (and what the system actually does)

- **"the section tripped" / "sekcja wywala"** — supply was refused because the section power budget
  check returned `false`. There is no fuse; it's a check in the code.
- **"adopt a card as a house card"** — see CAMP-84: when a welcome card is refused at a site, we
  raise an event so the campsite can turn it into its own house card.
- **"the limit is advisory"** — the power budget is checked, not reserved. See OPS-37 and the
  power-budget notes.
