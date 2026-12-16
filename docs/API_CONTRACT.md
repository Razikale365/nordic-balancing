# Public API Contract

This document defines the public interface of `nordic-balancing`, the semantics of
its normalised records, its Python and dependency support policy, and its
compatibility rules.

## Public API surface

The public API consists of:

- Every name listed in `nordic_balancing.__all__`:
  - Client classes: `EnergiDataServiceClient`, `ESettClient`, `EntsoeClient`,
    `FingridClient`, `SvKClient`.
  - Record and report dataclasses: `ImbalancePrice`, `ReserveCapacity`,
    `MarketChange`, `Divergence`, `ReconciliationReport`, `CapacityDivergence`,
    `CapacityReconciliationReport`.
  - Enums: `BiddingZone`, `Direction`, `ReserveProduct`, `DivergenceKind`,
    `PlaceholderPattern`.
  - Functions: `changes_between`, `placeholder_pattern`, `reconcile_imbalance_prices`,
    `reconcile_reserve_capacity`, `to_frame`.
  - Exceptions: `NordicBalancingError`, `SourceError`, `RateLimitError`.
  - Constants: `CHANGES`, `INTERVAL`, `__version__`.
- The documented constructor parameters, public methods, properties, dataclass
  fields (including field order and type annotations) and enum member names and
  values of those exported symbols.
- The `source` identifier strings on records and `RateLimitError`:
  `"energidataservice"`, `"esett"`, `"fingrid"`, `"svk"`, and `"entsoe"`.

Everything else is private:

- Submodules (`nordic_balancing.models`, `nordic_balancing.sources.*`,
  `nordic_balancing.reconcile`, `nordic_balancing.changes`,
  `nordic_balancing.frame`, `nordic_balancing.errors`, and internal `_` modules)
  are not public import paths; import public symbols from `nordic_balancing`.
- Any `_`-prefixed attribute, function, class, or module is private.
- For data constants (`CHANGES`, `INTERVAL`), only the type is part of the API
  surface. Adding a new dated `MarketChange` entry to `CHANGES` is a data update,
  not an API change. `CHANGES` covers changes to imbalance-price definitions;
  changes to a capacity market's definition (for example the EDS FCR-N/FCR-D
  price-basis change at `2024-02-01`) are documented per dataset under "Capacity
  market methods", not as `MarketChange` entries. `changes_between(start, end)`
  returns the changes taking effect strictly inside `(start, end)`: a change at
  `start` already applies to the whole window, and one at `end` to none of it.
  `changes_between` raises
  `ValueError` when `end` is before `start`, and when `zones` is given but is
  empty or contains a value that is not a `BiddingZone` — a bare `BiddingZone`
  or zone-name string is not an iterable of zones and raises the same
  `ValueError` the client query methods raise for it.

`tests/test_public_api.py` compares the public surface against
`tests/api_snapshot.json` and fails on any unrecorded addition, removal, or
signature change. It also records whether each dataclass is frozen and slotted,
each enum's base class (`StrEnum` or `IntEnum`), each dataclass field's `compare`
and `repr` flags and `default_factory`, every public non-callable class attribute,
and public enum methods and properties.

Regenerate the snapshot intentionally with:

```bash
UPDATE_API_SNAPSHOT=1 uv run pytest tests/test_public_api.py
```

## Record field semantics and data contracts

Record and report dataclasses are slotted, so they have no `__dict__` and `vars(record)`
raises `TypeError`. Read fields by attribute access.

### Capacity market methods

- `EnergiDataServiceClient.capacity_market(product, start, end, *, zones=(DK1, DK2))`
  returns `list[ReserveCapacity]`: aFRR (`AfrrReservesNordic`) for all 12 Nordic
  zones from `2022-12-07T23:00Z`, or mFRR (`mFRRCapacityMarket`) for DK1/DK2 from
  `2023-06-20T22:00Z`. `product` must be a `ReserveProduct`, and `zones` must be a
  non-empty iterable of `BiddingZone` values. Other mFRR zones raise `ValueError`.
  Each hourly row supplies UP and DOWN marginal EUR/MW prices and procured MW,
  expanded to four quarters with hourly `resolution`. Procured volume includes
  cross-border allocation; demand and DKK prices remain in `raw`. Results sort
  by `(start, zone, direction)` and are filtered to `[start, end)`.
- EDS `ReserveProduct.FCR_N = "FCR-N"` and `ReserveProduct.FCR_D = "FCR-D"`
  use `FcrNdDK2` for DK2 and SE1–SE4 from `2021-11-09T23:00Z`. Only
  `AuctionType == "Total"` is emitted: `PurchasedVolumeLocal` is the area's MW
  and `PriceTotalEUR` is EUR/MW per hour. Other auction rows for the same hour,
  area and source product are retained in `raw["auctions"]`; auction rows
  without a Total, a repeated Total or a repeated auction of the same type for one
  hour, area and product, an unknown product name, or a row for another known
  product raise `SourceError`.
  FCR-N is symmetric (`Direction.NONE`); `FCR-D upp` maps to `UP` and
  `FCR-D ned` to `DOWN`. Before `2024-02-01` prices are average prices; from
  that date each auction has a marginal price and Total is the volume-weighted
  average of the auctions (common to all areas).
  On the last Sunday of October `FcrNdDK2` has no 00:00 UTC hour and publishes
  HourUTC 01:00 (HourDK 02:00) and 01:01 (HourDK 02:01) instead; these are
  returned as 00:00 and 01:00 UTC (verified against ENTSO-E A81 and SvK Mimer),
  with `raw` keeping the published `HourUTC`. Only that exact pattern is mapped:
  any other HourUTC off a 15-minute boundary, or a 01:01 row on a day that also
  has a 00:00 row, raises `SourceError`.
- EDS `ReserveProduct.FCR = "FCR"` uses `FcrDK1` for DK1 only, from
  `2021-01-18T23:00Z`:
  `FCRdomestic_MW` and `FCRdk_EUR` supply volume and price, with
  `Direction.NONE`; other source columns stay in `raw`. These FCR datasets
  expand hourly records to quarters with hourly `resolution`; null volume or
  price becomes `None`. Pass `zones=(BiddingZone.DK1,)` for FCR or
  `zones=(BiddingZone.DK2,)` / covered SE zones for FCR-N/FCR-D; the existing
  default `(DK1, DK2)` raises `ValueError` for all three products.
  On the last Sunday of October `FcrDK1` publishes no 01:00 UTC hour (the
  second 02:00 local); its other rows are labelled consistently, so that hour is
  absent from the result rather than mapped.
- `EntsoeClient.capacity_market(product, start, end, *, zones=(NO1, NO2, NO3, NO4, NO5))`
  returns FCR-N for Norwegian zones from `2014-09-30T22:00Z` (all five zones;
  checked live 2026-10-16), using A81/B95/A52 and market agreement A01. For
  FCR-N, documents must be A81/A52; series must be B95 with symmetric flow A03,
  quantity unit MAW and currency EUR. The mFRR bullet below states its own rules.
  `quantity` supplies MW and
  `procurement_Price.amount` supplies EUR/MW per hour; hourly points expand to
  quarters with `Direction.NONE`, retaining hourly `resolution`. A03 omitted
  positions continue the preceding quantity and price. Identical FCR-N quantity
  and price repeats collapse after A03 filling, whether from another document,
  ZIP member or TimeSeries. Differing values raise `SourceError`, retaining the
  existing FCR-N duplicate message. Repeated positions within one Period still
  raise. Other products/zones raise `ValueError`.
  Returned A81 delivery-day Periods are validated and A03-filled in full, then
  clipped to each query chunk; non-overlapping Periods contribute no records.
  Results sort by `(start, zone, direction)` and are filtered to `[start, end)`.
  ENTSO-E does not name the product; the series is FCR-N because the identical
  query returns EDS's FCR-N figures for SE and DK2. ENTSO-E's FCR-N documents for
  delivery days 2014-12-15 to 2014-12-19 and 2016-10-26 to 2016-11-03 are malformed
  (price and quantity in separate series, Periods spanning several days, and a price
  series scaled by 100), so a query covering those days raises `SourceError` rather
  than guessing. Every other delivery day from 2014-09-30T22:00Z to 2026-10-15 parses
  (scanned live 2026-10-16).
  Both FCR-N and mFRR capacity requests use **7-day chunks**. If an acknowledgement
  Reason text contains `exceeds the allowed maximum`, that capacity chunk is split
  at the hour nearest its midpoint (for an odd number of hours, the later hour) and each half is
  retried recursively, stopping at a minimum of one hour. An instance-limit
  acknowledgement at that floor raises `SourceError`. Each half reuses full
  delivery-day validation/A03 filling followed by clipping, preventing gaps and
  duplicate quarters. Existing HTTP retry and token-redaction rules are unchanged.
  A85 imbalance requests retain their 366-day chunk policy and do not use this
  capacity-only halving.
- `FingridClient.capacity_market(product, start, end)` returns FI `ReserveCapacity`
  for FCR-N (NONE, price/volume datasets 317/316, from 2014-01-01T00:00Z), FCR-D
  UP (318/315, from 2014-01-01T00:00Z), FCR-D DOWN (283/281, from
  2021-04-21T22:00Z), and mFRR UP/DOWN (329/327 and 330/328, from
  2022-11-30T23:00Z). Volume is hourly-market procured MW, excluding yearly-market
  FCR. Price and volume join on hour start, retaining an hour present in either
  dataset with the missing value `None`. Raw rows remain under `price` and `volume`.
  Each hourly level expands to four quarters with hourly `resolution`, clipped
  to `[start, end)` and sorted by `(start, zone, direction)`. Duplicate starts,
  off-hour starts, non-hourly durations and non-finite values raise `SourceError`.
  Other products raise `ValueError`; there is no `zones` parameter.
  `series()`, its hourly-policy dataset set and `imbalance_prices()` are unchanged.
- `EntsoeClient.capacity_market` also accepts `ReserveProduct.MFRR` for NO1–NO5
  and FI, keeping the NO1–NO5 default. It queries A81/B95/A47 with market agreement
  A01; requires EUR, MAW and PT60M; and maps flow A01 to UP and A02 to DOWN.
  A03 continuation, whole-day validation/clipping and expansion apply. As for
  FCR-N, identical quantity/price repeats from another document, ZIP member or
  TimeSeries in the same document collapse by `(zone, start, direction)`, comparing
  values after A03 filling. Conflicting repeats raise `SourceError`. Repeated
  positions within one Period of one series still raise.
  Before this comparison, mFRR-only placeholder Periods are ignored under a narrow
  rule: exactly one Point, at position 1, with quantity 0 and price 0, and another
  non-placeholder TimeSeries in the **same response** must provide values for the
  same zone, direction and exact Period start/end. Without that counterpart, the
  zero/zero series is kept as real data, and each of its records carries
  `raw["lone_placeholder"] = True`; the key is absent from every other record. If
  repeats of the same key have equal values, the record without the key wins on
  collapse: a real series that confirms 0/0 outranks the placeholder shape. Nonzero one-Point series, multiple-Point
  series and malformed series are not exempted. All source metadata and points
  are validated before filtering, independent of document/member order.
  Observed on delivery day **2025-06-05** (Period starts **2025-06-04T22:00Z**)
  for NO1-NO5 and FI: a live FI cross-check found the real series matched
  Fingrid **24/24 hours**, while the placeholder series matched **0/24**.
  After filtering, identical repeats collapse and differing values raise as above.
  This placeholder rule remains mFRR-only; it does not apply to FCR-N. FCR-N with FI raises
  `ValueError`: ENTSO-E has no Finnish FCR. The mFRR product was verified live
  against Fingrid (FI) and SvK
  (SE3), matching all 48 hour-directions per source on 2026-10-08. Reproduce with `examples/fi_no_capacity/cross_check.py`.
  ENTSO-E mFRR coverage starts at delivery day **2024-02-12** for NO1-NO5
  (first interval **2024-02-11T23:00Z**) and delivery day **2024-11-13** for FI
  (first interval **2024-11-12T23:00Z**), from a live historical search.
  Early documents repeat identical TimeSeries; the same mFRR collapse rule applies.
- `SvKClient.capacity_market(product, start, end, zones=(SE1, SE2, SE3, SE4))`
  returns `list[ReserveCapacity]` for Swedish aFRR and mFRR capacity markets.
  Other products raise `ValueError`.

Every client enforces the same data contracts (C1–C8 in [README.md](../README.md));
any violation raises `SourceError`.
See [FIELD_MATRIX.md](FIELD_MATRIX.md) for per-source field availability and how unpublished intervals appear.

### Intervals and resolution

- `start` (`datetime`): the inclusive start of the 15-minute settlement interval as
  a timezone-aware UTC `datetime` (`tzinfo` is `datetime.UTC`). Passing a
  `start` that is not a `datetime` raises `TypeError`. Passing a naive
  `start`, or one with a non-zero UTC offset, to `ImbalancePrice` or
  `ReserveCapacity` raises `ValueError`; a `start` in another time zone at offset
  zero (for example `Europe/London` in winter) is converted to UTC.
- `end` (`datetime` property): the exclusive end of the interval, equal to
  `start + INTERVAL` where `INTERVAL = timedelta(minutes=15)`.
- Query window (`[start, end)`): client query methods require timezone-aware
  `start` and `end` datetimes (converting any UTC offset to UTC) with `end > start`
  and return only intervals whose `start` is in `[start, end)`, at any sub-second
  precision of `start` and `end`. Precision below a microsecond (a pandas
  `Timestamp` with nanoseconds) is dropped. A `start`/`end` that is not a `datetime`
  raises `TypeError`; an aware datetime whose UTC conversion overflows the
  representable range (near `datetime.min`/`max`) raises `ValueError`, and so
  does any `start`/`end` outside the years 2 to 9997 in UTC.
  Records returned by a source outside the
  requested query window raise `SourceError`.
- `resolution` (`timedelta`): the publication interval at which the source
  published the record (`timedelta(minutes=15)` or `timedelta(hours=1)`). When a
  source published an hourly value, it is expanded into four 15-minute records
  across that hour while `resolution` retains `timedelta(hours=1)`.
  `FingridClient.series()` expands hourly records only for datasets 319, 244, 106,
  and 369; an hourly record in any other dataset raises `SourceError`. The EDS
  `ImbalancePrice` dataset publishes every quarter hour; a zone whose rows are
  all on the hour across more than one hour raises `SourceError` rather than
  returning records mislabelled as 15-minute.

### `ImbalancePrice`

Frozen, slotted dataclass representing the imbalance price and its components for
one bidding zone and one 15-minute UTC interval. Prices are in EUR/MWh unless the
field name states otherwise:

- `start: datetime` — UTC start of the 15-minute interval.
- `zone: BiddingZone` — Nordic bidding zone (`DK1`, `DK2`, `FI`, `NO1`–`NO5`,
  `SE1`–`SE4`).
- `imbalance_price_eur: float | None` — single imbalance settlement price in
  EUR/MWh.
- `imbalance_price_dkk: float | None` — imbalance settlement price in DKK/MWh.
- `spot_price_eur: float | None` — day-ahead spot price in EUR/MWh.
- `dominating_direction: Direction | None` — dominating regulation direction in
  the interval (`Direction.UP = 1` when the system was short and needed upward
  regulation, `Direction.DOWN = -1` when long, `Direction.NONE = 0`).
- `satisfied_demand_mw: float | None` — satisfied regulation demand in MW.
- `afrr_up_vwa_eur: float | None` — aFRR upward volume-weighted average price in
  EUR/MWh.
- `afrr_down_vwa_eur: float | None` — aFRR downward volume-weighted average price
  in EUR/MWh.
- `mfrr_up_price_eur: float | None` — mFRR upward regulating price in EUR/MWh.
- `mfrr_down_price_eur: float | None` — mFRR downward regulating price in EUR/MWh.
- `source: str` — provider identifier (`"energidataservice"`, `"esett"`,
  `"fingrid"`, or `"entsoe"`).
- `resolution: timedelta` — publication interval at the source.
- `raw: Mapping[str, Any]` — read-only view of the underlying source record
  (`compare=False, repr=False`).

### `ReserveCapacity`

Frozen, slotted dataclass representing procured reserve capacity and price for one
bidding zone, product, direction, and 15-minute UTC interval:

- `start: datetime` — UTC start of the 15-minute interval.
- `zone: BiddingZone` — Nordic bidding zone (`SE1`–`SE4` for `SvKClient`;
  all 12 zones for EDS aFRR, DK1/DK2 for EDS mFRR, DK2/SE1–SE4 for EDS
  FCR-N/FCR-D, DK1 for EDS FCR, FI for Fingrid, NO1–NO5 for ENTSO-E FCR-N,
  and NO1–NO5/FI for ENTSO-E mFRR).
- `product: ReserveProduct` — reserve product (`ReserveProduct.MFRR = "mFRR"`,
  `ReserveProduct.AFRR = "aFRR"`, `ReserveProduct.FCR_N = "FCR-N"`,
  `ReserveProduct.FCR_D = "FCR-D"`, or `ReserveProduct.FCR = "FCR"`).
- `direction: Direction` — `Direction.UP` or `Direction.DOWN` for products
  procured per direction (aFRR, mFRR, FCR-D). For a symmetric product (FCR-N,
  FCR) it is `Direction.NONE`: the volume is available in both directions and
  the price is paid once, so count such a record in both directions when summing
  volume per direction, and once when summing cost.
- `price_eur_per_mw: float | None` — capacity price in EUR per MW per hour.
- `volume_mw: float | None` — procured capacity volume in MW.
- `source: str` — provider identifier (`"svk"`, `"energidataservice"`, `"entsoe"`, or `"fingrid"`).
- `resolution: timedelta` — publication interval at the source.
- `raw: Mapping[str, Any]` — read-only view of the underlying source record
  (`compare=False, repr=False`).

### Missing vs unpublished values, numbers, duplicates, and `raw`

- **Missing vs unpublished**: an interval that the source did not return is absent
  from the returned list; clients never fill gaps. A field set to `None` on a
  returned record means the source has not published that value yet or does not
  provide that field. eSett, Svenska kraftnät and Energi Data Service records that
  lack a value key or a requested column raise `SourceError`; only an explicit null
  becomes `None`, except that eSett DK1/DK2 mark an unsettled interval with `0.0`
  in every price column (`imblSalesPrice`, `imblPurchasePrice`, `upRegPrice`,
  `downRegPrice`) and an `imblSpotDifferencePrice` that is not exactly `0` (minus
  the spot price, or null), which maps to `None` the same way (prices and
  direction), whatever its `mainDirRegPowerPerMBA`. An all-zero row whose spot
  difference is exactly `0` is a settled price of `0.0` (the spot price was `0.0`
  too) and is kept with its direction. Known limitation, accepted: a placeholder for
  an interval whose spot price is exactly `0.0` cannot be told apart and is returned
  as a settled `0.0`; none was seen in 2025-2026.
  Known limitation, accepted: eSett FI (since at least October 2026) first
  publishes part of its intervals with `imblSalesPrice` `0.0` about an hour after
  they end and replaces it with the settled price about two hours later; that
  interim `0.0` is returned as a price. In polls every 15 minutes from 24 October
  to 13 December 2026 this happened to 2,140 of 4,805 intervals: 1,164 of 1,200
  starting on the hour, 974 of 1,202 at a quarter past, 2 of 1,202 at a quarter to
  and none of 1,201 at half past. The others got the settled price directly. The
  `0.0` appeared 45 to 105 minutes after the interval ended in 2,133 cases, and the
  settled price arrived within three hours of the end in 2,106; three took more
  than a day, at most 85 hours. No column tells the interim `0.0` apart from a
  settled `0.0`, which FI has dozens of times a month (36 in November 2026). Until
  eSett's settled price arrives (usually within three hours of the interval's
  end), use Fingrid or ENTSO-E, which publish the settled price from the start:
  for those 2,140 intervals their first value matched eSett's settled price in
  2,131 and was never `0.0`.
- **Numbers**: numeric source values must be finite JSON numbers convertible to
  `float` (`bool`, `NaN`, and infinities are rejected with `SourceError`).
  ENTSO-E XML values must be ASCII `xs:decimal` text and positions ASCII
  `xs:positiveInteger` text (`1_0`, `1e5` and non-ASCII digits raise); a singleton
  field read by the parser that appears twice raises `SourceError` rather than using
  either value. Likewise, a JSON response with a repeated member name at any depth,
  or nested more than 32 objects or arrays deep, is undecodable: it is retried within
  `max_retries` and then raises `SourceError`.
- **Pagination and duplicates**: paginated fetches must match the total row count
  reported by the source. Energi Data Service reports `total` per page: it pages by
  offset, with a sort key unique per row, until a page returns fewer than the page
  size, and a page whose `total` differs from its record count raises `SourceError`. Duplicate source records for the same series key raise
  `SourceError`, with the following documented exceptions:
  - ENTSO-E imbalance prices (A85): an interval published under distinct price
    categories (`A04` and `A05`) at the same resolution with an equal price
    collapses to one record,
    keeping all categories in `raw["categories"]`. An equal price under any other
    category code raises `SourceError`.
  - ENTSO-E FCR-N and mFRR capacity (A81): identical quantity/price repeats across
    documents, ZIP members or TimeSeries collapse by zone, quarter and direction
    after A03 filling; differing values and repeated positions within a Period
    raise. The separately documented placeholder filter applies only to mFRR.
  - Fingrid: where hourly and 15-minute records overlap around the March 2025
    transition (datasets 319, 244, 106, 369), the hourly value is kept before
    `2025-03-18T23:00Z` and the 15-minute value from then on, with the other
    preserved in `raw["<dataset>_superseded"]`.
- **`raw` isolation**: `raw` is a read-only `Mapping` over data private to that record
  (a deep copy, or a freshly decoded source row nothing else references); nested containers are never shared with caller input or across the
  four quarters of an expanded hourly record. Only the top-level mapping rejects
  writes, so treat nested values as read-only as well. Records — and the report
  dataclasses holding them — support `pickle`, `copy.deepcopy` and
  `dataclasses.asdict`; each produces detached copies. `to_frame()` omits `raw`
  and accepts records that are all exactly `ImbalancePrice` or all exactly
  `ReserveCapacity`; subclass instances raise `ValueError`.
- **Transport**: HTTP, network, and protocol errors raise `SourceError`, never raw
  `httpx` exceptions. HTTP 429 and 503 responses are retried within `max_retries`
  and then raise `RateLimitError` (or immediately when `Retry-After` exceeds
  300 seconds). `Retry-After` delay-seconds accepts ASCII digits with an optional
  decimal fraction; HTTP-date values are converted to a delay, and missing or
  malformed values use the default 10-second delay. HTTP 502, 504, 527 and 599
  (gateway errors; the ENTSO-E gateway was seen answering 599 for a connect timeout
  and 527 for an interrupted connection), timeouts, dropped connections and
  undecodable response bodies are retried within
  the same `max_retries` budget and then raise `SourceError`. Every client raises
  `ValueError` at construction for a `base_url` that is not an absolute http or https
  URL or that contains a user name or password; `EntsoeClient` and `FingridClient`,
  which send an API key, also require `https`. A query that needs HTTP after an owned client is closed raises `RuntimeError`
  for Energi Data Service, eSett, Fingrid and SvK; ENTSO-E wraps it as
  `SourceError("entsoe: request failed (RuntimeError)")`. Calling `close()` leaves a
  caller-supplied HTTP client open, although Fingrid closes its own authenticated
  wrapper.

### Value lifecycle: when a returned value is not final

Every source serves only its current values, so a record shows what the source held at the
moment of the request. A value can be in one of four states, and the library can tell them
apart only where the source does:

- **Unpublished**: the source has no value yet. The record is absent, or the field is `None`.
- **Placeholder**: the source returns a number that stands in for a value it has not filled in.
- **Partial**: the value is real but incomplete, and a known later step will change it.
- **Published**: none of the above. A published value can still be changed by the source
  later (a revision); no source says when or why. In polls from 24 October to 11 November
  2026, imbalance prices were revised between two hours and ten days after they first
  appeared.

The table lists every placeholder and partial value known so far, what the library returns for
it, and how a caller can tell. Each row is described in full elsewhere in this document.

| Source and field | What the source returns | What the library returns | How to tell |
|---|---|---|---|
| eSett, DK1/DK2 imbalance prices | Placeholder: `0.0` in every price column, with a spot difference that is not exactly `0` | `None` | Nothing to do. If the spot price is exactly `0.0` the placeholder is returned as `0.0`: compare with Energi Data Service. |
| eSett, FI imbalance price | Placeholder: `0.0` about an hour after the interval ends, replaced about two hours later; mostly intervals starting on the hour or at a quarter past | `0.0` | Compare with Fingrid or ENTSO-E, which have the settled price from the start. |
| Energi Data Service, `afrr_up_vwa_eur` and `afrr_down_vwa_eur` | Placeholder: often `0.0` while the imbalance price is still null | `0.0` | Treat as unknown while `imbalance_price_eur` is `None`; `placeholder_pattern(record)` returns `PlaceholderPattern.EDS_AFRR_AVERAGE` for such a record. |
| Energi Data Service, FCR-N and FCR-D price | Partial: the Total is the volume-weighted average of the auctions cleared so far | The Total as published | `raw["auctions"]` lists the auctions behind it; a later auction changes the Total. |
| Fingrid, mFRR capacity | Placeholder: a whole delivery day at 0 EUR/MW, filled in later | The zeros as published | Compare with `EntsoeClient.capacity_market` using `reconcile_reserve_capacity`. |
| ENTSO-E, mFRR capacity | Placeholder: a Period with one Point of quantity 0 and price 0 | Dropped when the same response has the real series for that zone, direction and Period; otherwise the zeros, with `raw["lone_placeholder"] = True` on each record | `placeholder_pattern(record)` returns `PlaceholderPattern.ENTSOE_LONE_PLACEHOLDER` for such a record. Compare with the national source where there is one. |

`placeholder_pattern(record)` takes one `ImbalancePrice` or `ReserveCapacity` and returns the
`PlaceholderPattern` the record fits, or `None`; any other argument raises `TypeError`. The
patterns are `EDS_AFRR_AVERAGE` (an Energi Data Service record with `afrr_up_vwa_eur` or
`afrr_down_vwa_eur` equal to `0.0` while `imbalance_price_eur` is `None`) and
`ENTSOE_LONE_PLACEHOLDER` (an ENTSO-E record with `raw["lone_placeholder"]` set to `True`).
A match means the record fits a known placeholder pattern, not that the value is wrong: an
aFRR average of `0.0` often stays `0.0`, and a zero/zero day can be genuine. Patterns that
need a second source or a later poll (eSett's Finnish `0.0`, Fingrid's zero day, a partial FCR
total) cannot be seen in one record and are not covered.

No placeholder or partial value is known for Fingrid or ENTSO-E imbalance prices, for
Svenska kraftnät, or for the other Energi Data Service capacity datasets. A zero from any
source that another source contradicts at the same moment is more likely a placeholder than
a price: `reconcile_imbalance_prices` and `reconcile_reserve_capacity` report such
differences.

## Supported Python and dependencies

- **Python**: every CPython release `>= 3.11` that is still under upstream support
  (Python 3.14 is added in `0.3.0`, Python 3.11 in `1.0.0`). CI tests every
  classified version
  (`tests/test_package.py::test_python_floor_is_3_11_and_ci_tests_every_classified_version`).
- **Runtime dependencies**: `httpx>=0.27,<1` is the only required runtime
  dependency, tested at the floor (`0.27.x`) and at the latest allowed release.
  When `httpx` 1.0 ships, it is evaluated in the next minor release.
- **Optional dependencies**: `pandas` (`nordic-balancing[pandas]`) stays an
  optional extra and is imported only when `to_frame()` is called.

## Compatibility and deprecation policy

*Applies from 1.0; during 0.x, breaking changes are listed in
[CHANGELOG.md](../CHANGELOG.md).*

- **Semantic Versioning**: from `1.0.0`, releases follow SemVer on the public API
  surface defined in this document. The API snapshot test
  (`tests/test_public_api.py::test_public_api_snapshot` against
  `tests/api_snapshot.json`) is the definition of the public surface.
- **Deprecations**: deprecated public names, parameters, methods, or fields emit
  `DeprecationWarning` with `stacklevel` pointing at the caller and the version
  that removes the feature named in the message, for at least one minor release
  before removal.
- **Provider-side changes**: a provider-side API or payload change that makes a
  client raise on valid upstream data is addressed in a bug-fix release.
- **Tightened validation**: tightening a check so that previously accepted data now
  raises is a documented behaviour change in a minor release.
- **0.x series**: during `0.x`, breaking changes may occur between releases and are
  listed in [CHANGELOG.md](../CHANGELOG.md).

## Design decisions

Deliberate choices that are part of the contract. Changing any of them is a
breaking change under the compatibility policy above.

- **Resolution is publication cadence.** `resolution` records publication cadence,
  not information content: quarters before `2025-03-18T23:00Z` are labelled
  15 minutes where the source published 15-minute intervals, even though the four
  quarters of an hour carried a single hourly value
  (`examples/mfrr_transition/README.md`;
  `examples/entsoe_py_comparison/REPORT.md`). Covered by
  `tests/test_esett.py::test_resolution_transition_preserves_source_publication_intervals`,
  `tests/test_esett.py::test_live_hourly_to_quarter_hour_transition`,
  `tests/test_entsoe_imbalance.py::test_live_matches_esett_prices_but_not_its_resolution_label`,
  and
  `tests/test_fingrid_imbalance.py::test_hourly_records_expand_in_imbalance_prices_with_hourly_resolution`.
- **`None` is defined per source.** `None` meaning is defined per source, as
  stated in [FIELD_MATRIX.md](FIELD_MATRIX.md): a field that a source never
  provides is `None` on every record from that source, and in a field that a
  source does provide, `None` means the source returned no value (unpublished or
  null). Covered by
  `tests/test_field_matrix.py::test_field_matrix_doc_matches_dataclass_fields_and_expectations`,
  `tests/test_field_matrix.py::test_imbalance_price_never_provided_fields_are_none_and_column_mapping`,
  `tests/test_field_matrix.py::test_reserve_capacity_never_provided_fields_are_none_and_column_mapping`,
  `tests/test_energidataservice_imbalance.py::test_parses_published_and_unpublished_intervals`,
  and `tests/test_esett.py::test_parses_published_and_null_prices_and_sorts`.
- **Strict ENTSO-E parsing.** `EntsoeClient`'s strict parser raises
  `SourceError` on differing dual-category prices and on curve types `A02`, `A04`,
  and `A05`, which `entsoe-py` may tolerate. None of these occurred in the 60 live
  zone-windows checked. Conflicting dual-category prices are covered by
  `tests/test_entsoe_imbalance.py::test_rejects_dual_prices_for_the_same_interval` and
  `tests/test_entsoe_imbalance.py::test_fixture_v45_conflicting_dual_categories_raise`.
  Rejection of curve types `A02`, `A04` and `A05` is covered by
  `tests/test_entsoe_imbalance.py::test_rejects_malformed_documents`.
- **Synchronous by design.** Clients are synchronous over `httpx.Client`. A query
  is a modest number of rate-limited requests followed by CPU-bound parsing, where an
  async API would add little and double the surface to keep correct. Callers in async
  code can use `asyncio.to_thread`. A client instance may be shared across threads:
  it holds only its settings and the `httpx.Client`, which is thread-safe, and
  `FingridClient` keeps its request spacing under concurrent use
  (`tests/test_fingrid_imbalance.py::test_shared_client_spaces_requests_across_threads`).
  `EntsoeClient` already runs up to `max_workers` requests in parallel, so threads of
  its own multiply that. Public client signatures are pinned by
  `tests/test_public_api.py::test_public_api_snapshot`. An async API, if added, will
  be an addition in a minor release, not a breaking change.
- **Reconciliation classifies, never merges.** Reconciliation classifies differences only;
  `reconcile_imbalance_prices` and `reconcile_reserve_capacity` never merge series
  or pick a source. The imbalance function is covered by
  `tests/test_reconcile.py::test_identical_records_produce_no_divergences`,
  `tests/test_reconcile.py::test_one_interval_can_have_several_divergences`,
  `tests/test_reconcile.py::test_zones_in_only_one_input_are_reported_not_silently_dropped`,
  and `tests/test_properties.py::test_reconcile_swapping_arguments_swaps_missing_counts`.
  `ReconciliationReport.divergences` is ordered by `(start, zone, kind)`, covered by
  `tests/test_reconcile.py::test_divergences_sorted_by_start_zone_kind` and
  `tests/test_reconcile.py::test_divergences_sort_zones_at_shared_start`.
  The exact ROUNDING/PRICE rule is: a difference `diff = abs(p - r)` is PRICE
  when `diff > tolerance_eur and not math.isclose(diff, tolerance_eur)` — so a
  difference that exceeds the tolerance only through binary float noise (for
  example `17.53 - 17.52 > 0.01` with the default `0.01`) is still ROUNDING —
  and ROUNDING when `diff` is non-zero and does not meet that test. Covered by
  `tests/test_reconcile.py::test_float_noise_at_tolerance_boundary_is_rounding`,
  `tests/test_reconcile.py::test_difference_exactly_at_tolerance_is_rounding`,
  and `tests/test_reconcile.py::test_rounding_divergence_within_tolerance`.
  A non-finite `imbalance_price_eur` (NaN or infinity) is neither "exactly
  equal" nor "within the tolerance": it is always a PRICE divergence, never
  identical or ROUNDING, covered by
  `tests/test_reconcile.py::test_non_finite_prices_are_price_divergences`.
  `reconcile_reserve_capacity` compares `(zone, product, direction, start)` keys
  over the intersection of zones AND the intersection of products in the inputs;
  zones and products present in only one input are listed in coverage fields.
  Directions, including `Direction.NONE` for FCR-N, are separate keys.
  `CapacityReconciliationReport.divergences` sorts by
  `(start, zone, product, direction, kind)`, using enum values. Missing records
  yield only a missing divergence. Price uses the same PRICE/ROUNDING and
  float-noise rules with `tolerance_eur_per_mw=0.01` (EUR/MW). Volume uses
  `tolerance_mw=0.0` (MW) and the same float-noise rule: differences above it
  yield VOLUME; those within it produce no divergence. Non-finite prices and
  volumes always yield PRICE and VOLUME respectively, including against `None`.
  Exactly one unpublished side yields UNPUBLISHED; if both price and volume are
  one-sided, one UNPUBLISHED detail names both fields. Both tolerances must be
  finite non-negative numbers, not bool. `identical` counts keys with no
  divergence. Covered by
  `tests/test_reconcile_capacity.py::test_17_oct_2026_fi_mfrr_zero_filled_capacity`,
  `tests/test_reconcile_capacity.py::test_zones_and_products_in_only_one_input_are_reported`,
  `tests/test_reconcile_capacity.py::test_common_zones_and_products_are_independent_intersections`,
  `tests/test_reconcile_capacity.py::test_keys_differing_only_in_direction_are_separate`,
  `tests/test_reconcile_capacity.py::test_divergences_sorted_by_start_zone_product_direction_kind`,
  `tests/test_reconcile_capacity.py::test_price_and_rounding_tolerance_boundaries`,
  `tests/test_reconcile_capacity.py::test_volume_default_and_custom_tolerance`,
  `tests/test_reconcile_capacity.py::test_non_finite_against_unpublished_also_diverges`,
  `tests/test_reconcile_capacity.py::test_unpublished_once_for_price_volume_or_both`,
  `tests/test_reconcile_capacity.py::test_invalid_tolerances_rejected`, and
  `tests/test_properties.py::test_reconcile_capacity_swapping_arguments_swaps_missing_counts`.
- **Fingrid hourly records only for verified datasets.** `FingridClient.series()` has a verified
  hourly policy only for datasets 319, 244, 106, and 369 (per-interval prices and
  direction). Hourly records from any other dataset raise `SourceError` rather
  than being repeated, since they may be additive totals. Covered by
  `tests/test_fingrid_imbalance.py::test_other_datasets_reject_hourly_records`,
  `tests/test_fingrid_imbalance.py::test_other_datasets_reject_overlapping_granularities`,
  `tests/test_fingrid_imbalance.py::test_imbalance_datasets_keep_their_hourly_policy`, and
  `tests/test_fingrid_imbalance.py::test_live_hourly_imbalance_prices_expand_to_quarters`.
- **eSett single price.** eSett: a price published in only one of the
  `imblSalesPrice` or `imblPurchasePrice` columns is taken as the single price
  (never observed in ~107k records sampled 2021-11 to 2026-10; differing non-null
  values raise `SourceError`). Covered by
  `tests/test_esett.py::test_allows_one_or_both_single_prices_to_be_missing`,
  `tests/test_esett.py::test_purchase_only_price_is_kept_not_dropped`, and
  `tests/test_esett.py::test_rejects_sales_purchase_disagreement`.
- **Checks stay strict where live data never tripped them.** ENTSO-E checks that never triggered on live
  data (60 zone-windows and all 12 zones for 2025, checked 2026-10-12) stay
  strict so they fail loudly if the API changes:
  - In an A85 imbalance-price document, a point outside the requested window
    raises `SourceError` (`entsoe-py` truncates its A85 results to the window; no
    extra points were observed). A81 FCR capacity documents always cover whole
    delivery days, so `capacity_market` validates the whole Period and keeps only
    the points inside the window. Covered by
    `tests/test_entsoe_imbalance.py::test_rejects_malformed_documents`,
    `tests/test_entsoe_imbalance.py::test_a03_fill_still_rejects_explicit_point_outside_chunk_window`,
    `tests/test_entsoe_capacity.py::test_entsoe_capacity_clips_whole_delivery_day_after_a03_fill`
    and
    `tests/test_entsoe_capacity.py::test_entsoe_capacity_two_chunks_clip_same_delivery_day_without_duplicates`.
  - A `TimeSeries` without `curveType` raises `SourceError`, although the element
    is optional in the XSD (every observed `TimeSeries` had `A03`). Covered by
    `tests/test_entsoe_imbalance.py::test_rejects_malformed_documents`.
  - When present, the response area (`area_Domain.mRID` or
    `controlArea_Domain.mRID`) must equal the bidding-zone EIC sent as
    `controlArea_Domain` (it did in every observed document). Covered by
    `tests/test_entsoe_imbalance.py::test_rejects_a_document_for_another_area` and
    `tests/test_entsoe_imbalance.py::test_accepts_a_document_for_the_requested_area`.
- **The ENTSO-E token never appears in a URL.** It is sent in the `SECURITY_TOKEN`
  request header, so `httpx`'s request logging (the URL at `INFO`) and proxies or
  servers that log URLs never see it. The header name is not in ENTSO-E's published
  guide but is accepted by the API; the daily live run exercises it, so a change on
  ENTSO-E's side fails loudly rather than silently. Redirects are never followed,
  even on a supplied client that enables them, so the header cannot reach another
  host (`tests/test_entsoe_imbalance.py::test_token_is_not_sent_to_a_redirect_target_even_if_the_client_follows_redirects`).
  Covered by
  `tests/test_entsoe_imbalance.py::test_token_never_reaches_httpx_or_httpcore_logs`,
  `tests/test_entsoe_imbalance.py::test_request_params_eic_codes_and_custom_base_url`
  and `tests/test_entsoe_imbalance.py::test_env_key_fallback_and_explicit_key_precedence`.
  Library exceptions still redact the token from any echoed text, covered by
  `tests/test_entsoe_imbalance.py::test_http_errors_include_status_and_redact_token` and
  `tests/test_entsoe_imbalance.py::test_transport_error_does_not_leak_token_or_url`.

## Known limitations

Every item below is classified for `1.0.0` as `accepted (part of the contract)` or
`to fix before 1.0`. No item is currently classified as `to fix before 1.0`.

- **Accepted (part of the contract).** eSett history starts at
  `2021-10-31T23:00Z`; nothing earlier exists in the eSett API. Covered live by
  `tests/test_esett.py::test_live_history_starts_2021_10_31_23z`.
- **Accepted (part of the contract).** `raw` is a read-only mapping over a deep
  copy private to each record. Only the top level rejects writes; nested
  containers are mutable but unshared, so treat them as read-only. Covered by
  `tests/test_models.py::test_raw_top_level_is_read_only`,
  `tests/test_models.py::test_raw_is_detached_from_the_source_record`,
  `tests/test_models.py::test_expanded_records_do_not_share_nested_raw`, and
  `tests/test_models.py::test_reserve_capacity_raw_is_detached_too`.
- **Accepted (part of the contract).** Energi Data Service:
  `DominatingDirection` must be `-1`, `0`, `1`, or `null` (observed values in
  ~16.8k records: only those and `null`); any other value raises `SourceError`.
  Acceptance of the numeric values and rejection of invalid numeric values are
  covered by
  `tests/test_energidataservice_imbalance.py::test_accepts_exact_dominating_directions`,
  `tests/test_energidataservice_imbalance.py::test_rejects_fractional_dominating_direction`,
  and `tests/test_energidataservice_imbalance.py::test_rejects_malformed_records`.
  `DominatingDirection=null` becomes `None`
  (`tests/test_energidataservice_imbalance.py::test_null_dominating_direction_is_none`).
- **Accepted (part of the contract).** Energi Data Service: while an interval's
  `ImbalancePriceEUR` is still `null`, `aFRRVWAUpEUR` and `aFRRVWADownEUR` are often
  `0.0` and can change later. In polls every 15 minutes from 24 October to 3 November
  2026, 847 of 1,481 such zeros (counted per interval, zone and direction) changed to a
  non-zero price when the imbalance price appeared, and the rest stayed `0.0`, which is
  also a normal settled value. The library returns them as published. Treat a `0.0` in
  `afrr_up_vwa_eur` or `afrr_down_vwa_eur` as unknown while `imbalance_price_eur` is
  `None`; a set imbalance price does not guarantee they are final.
- **Accepted (part of the contract).** Fingrid mFRR capacity: a whole delivery day can
  read 0 EUR/MW, with 0 MW in one or both directions. The hours from 2026-10-16T22:00Z
  to 2026-10-17T22:00Z read 0 EUR/MW in both directions, with 0 MW up and 650 MW down,
  when first polled on 2026-10-24, and the procured prices and volumes when polled on
  2026-10-30. ENTSO-E's mFRR series for FI had carried those same prices and volumes
  since 2026-10-24, in all 96 quarter-hours and both directions, so that day's zeros
  were values Fingrid had not filled in yet. The hours from 2025-12-11T22:00Z to
  2025-12-12T22:00Z read 0 MW at 0 EUR/MW in both directions on 2026-11-03. Nothing in
  Fingrid's datasets tells such a day apart from a day without procurement, so the
  library returns the zeros as published; where it matters, compare with
  `EntsoeClient.capacity_market` using `reconcile_reserve_capacity`.
- **Accepted (part of the contract).** SvK: `SvKClient` filters on every
  quarter-hour `start_time_utc` of the requested hours, so a move to 15-minute
  rows is fetched rather than filtered out; any record whose `start_time_utc`
  is not on the hour raises `SourceError`
  (`tests/test_svk.py::test_rejects_malformed_records`), and each hourly record
  expands into four 15-minute records
  (`tests/test_svk.py::test_expands_hourly_records_and_sorts_by_start_zone_direction`).
  Every record observed so far is hourly, and the dataset has no duration column.
  In `tests/test_live_recent.py`, the daily live sentinel `test_live_recent_svk`
  fetches a recent 24-hour window (`today - 8 days` to `today - 7 days`) of mFRR
  capacity records via `SvKClient.capacity_market` and verifies that records are
  returned on the 15-minute UTC grid within `[start, end)`, while
  `test_svk_may_have_moved_to_15_minute_records` queries `datastore_search`
  directly for the 200 most recent `mfrr_capacity_market` rows
  (`sort="start_time_utc desc"`, `limit="200"`) without an hour filter and asserts
  that every `start_time_utc` has zero minute, second, and microsecond fields.
- **Accepted (part of the contract).** The library never logs, and never puts a key in a
  URL or a request it logs. `httpcore` logs response headers at `DEBUG` and `httpx` logs the
  response status line at `INFO`, so a server that echoed a key in a response header or status
  line would expose it there; no supported provider is known to do so. A response body that
  echoes the key is rejected (`SourceError`, no provider text), in any letter case and
  in any encoding the JSON or XML decoder would turn back into the key.
- **Accepted (part of the contract).** A caller's `httpx` transport that reads a response
  body before returning it (some caching or logging wrappers do) hands over a body that
  `httpx` has already decompressed. The 64 MiB limit and the rejection of unrequested
  encodings still apply, but such a gzip body keeps only its first member, as in
  `httpx`. Responses read by the library itself are decompressed in bounded steps and
  keep every member. Covered by `tests/test_http.py::test_a_buffered_body_is_still_checked`
  and `tests/test_http.py::test_a_body_read_by_the_transport_is_not_read_again`.
- **Accepted (part of the contract).** Redirects are not followed and proxy errors
  are not retried: a `3xx` raises `SourceError` naming the status
  (`tests/test_http.py::test_fingrid_client_reports_redirect_status`), and an
  `httpx.ProxyError` is raised on the first attempt, since a refusing or misconfigured
  proxy is a setup problem rather than a transient one
  (`tests/test_http.py::test_a_proxy_error_is_raised_without_a_retry`).
