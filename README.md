# GetMovely open data: housing in England and Wales by district

Fourteen CSV files from ten studies of housing in England and Wales,
published by GetMovely (https://getmovely.co.uk), an independent, free
property website. Every figure is an aggregate built from HM Land Registry
Price Paid Data, the Energy Performance of Buildings register, Office for
National Statistics rent statistics and government council tax tables.

No file holds a row about one home. There are no addresses, no full
postcodes, no property reference numbers and no names anywhere in this pack.

Snapshot date: **2 December 2026**, except the flat floor file, which is the
CSV its page served on 21 December 2026, the day that study was published.
Each file is, byte for byte, the CSV its study page served on its own date,
with one exception: in `how-long-people-stay-by-district.csv` the year
columns of two rows are left empty here (see that file below).
The pages are updated when the source data is, so the site may show newer
figures than this snapshot.

## The ten studies and their files

| study | page | files |
|---|---|---|
| Leasehold and freehold by district | https://getmovely.co.uk/research/leasehold-freehold-statistics | `leasehold-freehold-by-district.csv` |
| Price per square metre | https://getmovely.co.uk/research/price-per-square-metre | `price-per-square-metre-by-district.csv`, `price-per-square-metre-by-postcode-area.csv` |
| How long people stay in their homes | https://getmovely.co.uk/research/how-long-people-stay-in-their-homes | `how-long-people-stay-by-district.csv`, `how-long-people-stay-cohorts.csv`, `how-long-people-stay-two-year-resales.csv` |
| How big homes are | https://getmovely.co.uk/research/how-big-are-homes-in-england-and-wales | `home-sizes-by-district.csv`, `home-sizes-by-built-form.csv` |
| The new-build premium | https://getmovely.co.uk/research/new-build-premium | `new-build-premium-by-district.csv` |
| The leasehold price gap | https://getmovely.co.uk/research/leasehold-price-gap | `leasehold-price-gap-by-district.csv` |
| What a better energy rating is worth | https://getmovely.co.uk/research/what-a-better-energy-rating-is-worth | `energy-rating-uplift-by-type-band-region.csv` |
| Homes coming to market | https://getmovely.co.uk/research/homes-coming-to-market | `sale-certificates-by-district.csv` |
| Council tax, private rents and gross yields | https://getmovely.co.uk/research/council-tax-and-rents-by-council | `council-tax-rents-yields-by-council.csv` |
| What a flat's floor, and a garden of its own, are worth | https://getmovely.co.uk/research/does-a-garden-add-value-to-a-flat | `flat-floor-against-street-by-region-era.csv` |

Each page states the full method and limitations. What follows is the short
version, enough to use a file without the page.

## What each file covers, and when it was built

The files were not all built on the same day or from the same release of the
source data. Check this table before setting one file beside another.

| file | data rows | source data runs to | built or last rebuilt |
|---|---|---|---|
| `leasehold-freehold-by-district.csv` | 409 | sales to 30 June 2026 | 22 September 2026 |
| `price-per-square-metre-by-district.csv` | 78,355 | sales to 1 September 2026; whole years 2015 to 2025 only | 2 December 2026 |
| `price-per-square-metre-by-postcode-area.csv` | 814 | years 2024 and 2025, from an earlier release than the district file | 9 November 2026 |
| `how-long-people-stay-by-district.csv` | 1,914 | sales to 28 August 2026 | 28 October 2026 |
| `how-long-people-stay-cohorts.csv` | 360 | sales to 28 August 2026 | 28 October 2026 |
| `how-long-people-stay-two-year-resales.csv` | 1,912 | purchases 2015 to 2023, followed to 28 August 2026 | November 2026 |
| `home-sizes-by-district.csv` | 1,594 | certificates lodged from 2008 to 2026 | 6 November 2026 |
| `home-sizes-by-built-form.csv` | 945 | the same | 6 November 2026 |
| `new-build-premium-by-district.csv` | 2,100 | sales completed in 2024 and 2025 | 16 November 2026 |
| `leasehold-price-gap-by-district.csv` | 4,043 | sales completed in 2024 and 2025 | 23 November 2026 |
| `energy-rating-uplift-by-type-band-region.csv` | 19 | second sales from 2010 to 2026 | 2 December 2026 |
| `sale-certificates-by-district.csv` | 2,286 | certificates lodged to 30 September 2026 | 25 November 2026 |
| `council-tax-rents-yields-by-council.csv` | 318 | council tax 2026-27, rents for October 2026, sales from September 2025 to August 2026 | 2 December 2026 |
| `flat-floor-against-street-by-region-era.csv` | 48 | flat resales from January 2017 to August 2026 | 15 December 2026 |

One known mismatch: the postcode-area file was built on 9 November and was
not rebuilt with the district file on 2 December. Its 2025 rows rest on
670,672 sales where the district file's 2025 rows rest on 751,594, because
more sales had been registered by the later build. The two files agree in
method, not in vintage, so a postcode-area median will not exactly equal a
figure recomputed from the district file.

Every file is UTF-8 with a header row, comma separated, with names in double
quotes where they may contain a comma. A blank cell means the figure was
held back or does not exist, never zero.

## Files

### `leasehold-freehold-by-district.csv`

One row per HM Land Registry district with at least 1,000 sold properties
(409 districts, 15,690,371 properties). The study page's national total of
15,707,680 also counts the 57 smaller districts left out of this file.

| column | meaning |
|---|---|
| `district` | HM Land Registry district name as printed in Price Paid Data |
| `properties` | properties with at least one category A sale since 1995, counted once at their most recent sale |
| `leasehold` | of those, the number whose most recent sale was recorded as leasehold |
| `leasehold_pct` | `leasehold / properties` as a percentage, one decimal |
| `houses`, `leasehold_houses`, `leasehold_houses_pct` | the same split for houses (detached, semi-detached, terraced) |
| `flats`, `leasehold_flats`, `leasehold_flats_pct` | the same split for flats and maisonettes |

Method: Price Paid Data, category A (standard price paid) sales from
1 January 1995, one row per property at its most recent recorded sale, tenure
as recorded on that transaction. A property that changed tenure after its
last sale (for example a leasehold house whose owner later bought the
freehold) is counted at the tenure of the last sale. Properties never sold
since 1995 are not visible to this method, so these are shares of sold
properties, not of the housing stock. Districts are as recorded at each
property's most recent sale, so some rows carry names from before local
government reorganisations.

### `price-per-square-metre-by-district.csv`

One row per year, postcode district and property type (78,355 rows, 2,152
postcode districts, 2015 to 2025). The part-year 2026 figures quoted on the
page are not in the file.

| column | meaning |
|---|---|
| `year` | calendar year of the sale |
| `postcode_district` | the outward half of the postcode, for example `SW19` |
| `property_type` | detached, semi-detached, terraced or flat; types are never pooled |
| `sales` | category A sales in that cell with a matched floor area |
| `median_gbp_per_sqm` | median of sale price divided by total floor area, pounds |
| `lower_quartile`, `upper_quartile` | the 25th and 75th percentiles of the same ratio, pounds per square metre |

Method: Price Paid Data category A sales, deleted records excluded, joined to
the total floor area on the property's most recent Energy Performance
Certificate and kept where that area is between 25 and 400 square metres.
Cells with fewer than 15 matched sales are left out; the rankings on the page
need 100. The file has no national row: the national medians on the page are
computed from the sales themselves and cannot be recovered by averaging
district medians. Floor area comes from the certificate, which can be older
or newer than an extension, so the ratio is indicative, not a valuation.

### `price-per-square-metre-by-postcode-area.csv`

One row per year, postcode area and property type (814 rows, 104 postcode
areas, 2024 and 2025). Same filters and floor-area match as the district
file, with each median computed from the area's sales themselves, never
pooled from district medians. Cells with fewer than 100 matched sales are
left out. See the note above on its build date.

| column | meaning |
|---|---|
| `year` | calendar year of the sale |
| `postcode_area` | the letters at the start of the postcode, for example `LS` |
| `area_name` | the post town the area is named after, for example Leeds; London areas read `London (SE)` and so on |
| `property_type` | detached, semi-detached, terraced or flat |
| `sales` | category A sales in that cell with a matched floor area |
| `median_gbp_per_sqm`, `lower_quartile`, `upper_quartile` | as in the district file |

### `how-long-people-stay-by-district.csv`

One row per district and property-type cut (1,914 rows: 317 current districts
plus England and Wales and Greater London pooled, each with six cuts).

| column | meaning |
|---|---|
| `district` | current HM Land Registry district name; `ENGLAND AND WALES` and `GREATER LONDON (ALL DISTRICTS)` are the pooled rows |
| `greater_london` | yes or no |
| `property_type` | all (the four types pooled, labelled as such), houses (detached, semi-detached and terraced together), detached, semi-detached, terraced or flat |
| `homes_sold_since_1995` | homes with at least one category A sale since 1995, classified by the type recorded at their most recent sale |
| `homes_sold_twice_or_more` | of those, homes with two or more sales (the ones that contribute completed intervals) |
| `long_held_homes`, `long_held_pct` | of the homes, those whose most recent sale was on or before 28 August 2006 (20 or more years before the data ends), and the share |
| `completed_intervals` | gaps between consecutive sales of the same home; a home sold three times contributes two |
| `median_years`, `lower_quartile_years`, `upper_quartile_years`, `mean_years` | the completed intervals in years (days divided by 365.25), one decimal |
| `resale_opened_intervals`, `resale_opened_median_years` | the same count and median, leaving out intervals whose opening sale was a new build |

In this pack a row's year columns (`median_years`, `lower_quartile_years`,
`upper_quartile_years`, `mean_years` and `resale_opened_median_years`) are left
empty when fewer than 10 intervals stand behind them. That applies to two rows
only, the City of London's detached and semi-detached houses (12 and 8 homes):
one home in each has been sold twice, so those figures would describe a single
resale. Their counts are kept. Every other row rests on 20 or more intervals.
The study page's own CSV still carries the two rows' year figures.

### `how-long-people-stay-cohorts.csv`

One row per area (England and Wales, Greater London), property-type cut and
purchase year from 1995 to 2024 (360 rows).

| column | meaning |
|---|---|
| `area`, `property_type` | as `district` and `property_type` above |
| `purchase_year` | calendar year of the category A sale that starts the stay |
| `homes_bought` | purchases in that year |
| `sold_again_within_2y`, `sold_again_within_5y`, `sold_again_within_10y`, `sold_again_within_15y`, `sold_again_within_20y`, `sold_again_within_25y` | of those, the number whose next recorded sale came within that many years; blank until every purchase in the year has had that much follow-up |
| `years_until_half_sold_again` | the number of years by which half the cohort had sold again; blank until half have |

### `how-long-people-stay-two-year-resales.csv`

One row per district and property-type cut (1,912 rows, the same districts
and pooled rows as the by-district file): the homes bought between 1 January
2015 and 31 December 2023, every one of which has had two full years of
follow-up, and the number whose next recorded sale came within two years.
Rows with fewer than 10 purchases are held back.

| column | meaning |
|---|---|
| `district`, `greater_london`, `property_type` | as in the by-district file |
| `purchase_years` | the purchase window, `2015-2023` |
| `homes_bought` | category A purchases in that window |
| `sold_again_within_2y` | of those, the number whose next recorded sale came within two years (730.5 days) |
| `sold_again_within_2y_pct` | the share, one decimal |

A resale within two years includes a renovation and resale, a relocation and
a probate sale alike. The sales record cannot tell them apart, so the page
calls these quick resales, not flips. The page ranks districts only with
1,000 or more purchases of the type and publishes the ranking as groups of
tied districts at one decimal, never as an ordered list.

Method for the three files: Price Paid Data category A sales from 1 January
1995. One home is one combination of postcode, building name or number, flat
identifier and street as written on the deed, and two sales of one home on
the same date count once. A home's district is the one recorded on the most
recent sale anywhere in its postcode, with districts abolished in local
government reorganisations mapped to the live district that now records most
of their postcodes' sales. Only homes sold at least once since 1995 are
visible, so the long-held share is understated. Completed intervals count
only the moves that have already happened, so their medians run short of a
true stay. The cohort columns are the measure to quote for "how long people
stay".

### `home-sizes-by-district.csv`

One row per district and property-type cut (1,594 rows: 317 current districts
plus England and Wales and Greater London pooled, each with up to five cuts).

| column | meaning |
|---|---|
| `district` | current HM Land Registry district name; `ENGLAND AND WALES` and `GREATER LONDON (ALL DISTRICTS)` are the pooled rows |
| `london` | yes or no |
| `property_type` | all (the four types pooled, labelled as such), house, flat, bungalow or maisonette |
| `n` | dwellings in that cell with a usable floor area on their latest certificate |
| `median_m2` | median total floor area in square metres, one decimal |
| `p25_m2`, `p75_m2` | the 25th and 75th percentiles of the same |
| `share_under_50` | percentage of `n` under 50 square metres, one decimal |
| `share_over_150` | percentage of `n` over 150 square metres, one decimal |

### `home-sizes-by-built-form.csv`

The same columns for houses only, with `built_form` in place of
`property_type` (945 rows). `built_form` is detached, semi-detached or
terraced, where terraced pools the register's mid-terrace, end-terrace,
enclosed mid-terrace and enclosed end-terrace values. District rows appear
only where the cell holds 500 or more houses.

Method for both files: the latest domestic Energy Performance Certificate per
property, from the Ministry of Housing, Communities and Local Government's
Energy Performance of Buildings Register for England and Wales, with the
total floor area the assessor recorded on that certificate, kept only where
that value is between 10 and 1,000 square metres. Park homes are excluded. A
dwelling's district is the district recorded on the most recent sale anywhere
in its postcode, mapped to live districts as in the holding-period files.
Dwellings in a postcode with no sale recorded since 1995 (8.1% of the sample)
have no district and appear only in the England and Wales rows, so the
district rows sum to slightly less than the pooled row. Cells of fewer than
10 dwellings are held back.

Limitations, which matter more here than the numbers do:

- **This is not the housing stock.** A certificate exists only for a home
  sold, let or built since 2008, plus voluntary assessments. The sample is
  20,028,737 dwellings, 73.3% of the 27,317,200 dwellings in England and
  Wales. Homes owner-occupied continuously since before 2008 are
  under-represented. The register's own guidance says the data "should not be
  interpreted as a true representation of the whole of the building stock in
  England and Wales".
- **Floor area is the assessor's figure, not a survey.** The register defines
  it as "the total enclosed floor area of the property, measured to the
  internal face of the external walls". It is close to gross internal area,
  but no published document states the two are interchangeable.
- **The register records whole square metres.** District medians land on
  whole or half metres and ties are common. A one square metre gap between
  two districts is inside the source's own recording precision.
- Medians are the figure to quote. Means are pulled up by a long tail of
  large detached houses.

### `new-build-premium-by-district.csv`

One row per district, property type and new-build flag (2,100 rows: 317
districts plus the England and Wales rows).

| column | meaning |
|---|---|
| `district` | HM Land Registry district name as printed in Price Paid Data; `ENGLAND AND WALES` is the pooled national row |
| `property_type` | detached, semi-detached, terraced or flat (flat includes maisonettes) |
| `new_build` | `yes` where HM Land Registry's new build flag is set on the sale, `no` otherwise |
| `sales` | sales in the window behind this row |
| `median_gbp_per_sqm` | median of price divided by the home's recorded floor area, pounds |
| `lower_quartile_gbp_per_sqm`, `upper_quartile_gbp_per_sqm` | the quartiles of the same |
| `median_price_gbp` | median price paid, pounds |
| `median_floor_area_sqm` | median total floor area from the energy certificate, square metres |

Method: Price Paid Data category A sales completed in 2024 and 2025,
excluding deleted records and zero prices, for the four property types above,
each matched to the total floor area on the home's latest Energy Performance
Certificate and kept only where that area is between 25 and 400 square
metres. 1,295,246 sales qualify, 65,443 of them new builds. Medians are
computed from the sales themselves, so the national rows are not an average
of the district rows. The district is the one recorded on the sale. Rows are
written only at 10 or more sales. The window starts in 2024 because the 2023
local government reorganisation abolished 17 districts whose sales are
recorded under their old names into March 2023.

Limitations:

- **A comparison of two populations, not of one home over time.** It says
  what new and existing homes sold for in the same window. It does not say
  what a new-build buyer recovers on resale.
- **The national figure and the district figures disagree in sign for
  detached houses**, because new detached homes are built in districts whose
  existing homes are cheaper per square metre. Use the district rows for the
  comparison and the national rows only as context.
- **Incentives are invisible.** Deposit contributions, paid stamp duty and
  included upgrades do not appear in the recorded price.
- **Shared ownership sales can record the share, not the whole home**, which
  reads as an unusually cheap new build. They are not separated out.
- **The floor-area match is not complete**: roughly three quarters of
  qualifying sales could be matched to a certificate with a usable floor
  area, and new builds are matched more often than average.
- **Property type is the only characteristic held constant** besides district
  and window. Bedrooms, garden, parking, floor, condition and service charges
  are not adjusted for.

### `leasehold-price-gap-by-district.csv`

One row per district, property type, tenure and new-build scope (4,043 rows:
317 districts plus the England and Wales rows).

| column | meaning |
|---|---|
| `district` | HM Land Registry district name as printed in Price Paid Data; `ENGLAND AND WALES` is the pooled national row |
| `property_type` | detached, semi-detached, terraced or flat (flat includes maisonettes) |
| `tenure` | `leasehold` or `freehold`, as recorded on the transaction |
| `sales_included` | `all` over every qualifying sale, `excluding new builds` over the same sales with new builds removed |
| `sales` | sales in the window behind this row |
| `median_gbp_per_sqm` | median of price divided by the home's recorded floor area, pounds |
| `lower_quartile_gbp_per_sqm`, `upper_quartile_gbp_per_sqm` | the quartiles of the same |
| `median_price_gbp` | median price paid, pounds |
| `median_floor_area_sqm` | median total floor area from the energy certificate, square metres |

Method: the same 1,295,246 sales as the new-build file, so the two are
directly comparable; 282,641 of them are leasehold. Every row is computed
twice, once over all those sales and once with new builds removed from both
sides, because new homes are both more often leasehold and dearer per square
metre and the second scope is what rules that explanation out. Rows are
written only at 10 or more sales.

Limitations:

- **Nothing here is about one lease.** Price Paid Data records that the
  interest sold was leasehold and nothing about the years remaining, the
  ground rent, the service charge or the freeholder.
- **The pooled national figures and the district figures disagree in sign
  for flats**, because leasehold flats are concentrated in London and other
  high-priced cities while freehold flats are a small scattered population in
  cheaper places. Use the district rows for the comparison.
- **A freehold flat is not the alternative to a leasehold one.** Only 4,207
  of the 220,741 flat sales here are freehold.
- **A flat sold with a share of the freehold is recorded as leasehold**,
  because the flat itself is held on a lease.
- **Shared ownership sales can record the share, not the whole home**, and
  those homes are usually leasehold. They are not separated out.
- **The floor-area match is not complete**, and flats in blocks are harder to
  match than houses.
- **Property type is the only characteristic held constant** besides
  district, tenure and window.
- **Leasehold reform is moving.** A gap measured on past sales reflects the
  rules those buyers faced.

### `energy-rating-uplift-by-type-band-region.csv`

What a better energy rating has been worth at the next sale: 19 rows, one for
England and Wales, four for property types, four for starting bands and ten
for regions.

| column | meaning |
|---|---|
| `scope` | `england_and_wales`, `type`, `band` or `region` |
| `group` | the name within the scope: England and Wales; Detached, Semi-detached, Terraced or Flat; from C, from D, from E or from F or G; or the region |
| `homes_rating_rose` | homes whose certificate band rose by one band or more between the two sales, in matched cells |
| `homes_rating_unchanged` | homes in the same cells whose band did not change |
| `matched_cells` | cells of the same region, property type, starting band, first-sale year and second-sale year with at least five homes in each group |
| `difference_pct` | median price growth of the homes whose band rose minus that of the unchanged homes, per cell, then the median over cells weighted by the homes whose band rose, as a percentage |
| `homes_rating_fell` | homes whose band fell, the check on the method |
| `difference_rating_fell_pct` | the same difference for those homes; blank under 200 homes |
| `second_sales_from`, `second_sales_to` | the years of the second sales covered |

Method: homes sold twice at full market value (category A, the same property
type both times, at least two years apart, the second price between a third
and five times the first), with the newest Energy Performance Certificate
lodged in the ten years before the first sale and the newest lodged between
the two sales, and floor areas within 10% of each other so that an extension
is not counted as an energy upgrade. No row rests on fewer than 200 homes
whose band rose.

Limitations: this is not the value of insulation alone, because a rating
usually rises with work that often comes with a wider refurbishment the
register cannot see; a band can move with revisions of the assessment method;
only homes sold twice with two certificates are included; region is the
finest geography; it is not a valuation of any home.

### `sale-certificates-by-district.csv`

One row per postcode district with a sale certificate since January 2023,
with `ENGLAND AND WALES` first (2,286 rows).

| column | meaning |
|---|---|
| `postcode_district` | the outward half of the postcode, or `ENGLAND AND WALES` |
| `marketed_sale_certificates_latest_3_months` | certificates lodged with the transaction type "marketed sale" in the newest three complete months of the register |
| `same_3_months_a_year_earlier` | the same months a year before |
| `change_pct` | the change between the two; blank under 20 certificates a year earlier |
| `marketed_sale_certificates_12_months`, `non_marketed_sale_certificates_12_months` | the newest twelve months, both kinds |
| `non_marketed_share_pct` | non-marketed over all sale certificates in those twelve months; blank under 20 |
| `latest_3_months` | which three months the first column covers |
| `register_through` | the last day of the register as loaded |

Method: domestic Energy Performance Certificates whose transaction type is
"marketed sale" or "non-marketed sale", counted by lodgement month and
postcode district. A home must have a certificate before it is marketed, so
the first is the earliest public count of homes being prepared for sale. The
second marks a sale agreed without open marketing, for example to a sitting
tenant or to family.

Limitations: these are certificates, not homes for sale, because a
certificate lasts ten years and many homes come to market with one they
already have. One landlord or developer lodging a batch can move a district
by hundreds of per cent in a quarter, which is why the page ranks no district
by its change. Some districts have very few certificates; the counts are
given as they are and the percentages are blank. The page also reports homes
advertised on Rightmove as GetMovely saw them. Those figures are not in this
file and are not offered under the Open Government Licence.

### `council-tax-rents-yields-by-council.csv`

One row per local authority in England and Wales (318 rows).

| column | meaning |
|---|---|
| `council_code`, `council`, `country` | ONS local authority code and name, and England or Wales |
| `council_tax_band_d_gbp`, `council_tax_year` | the council area's band D bill for the year, including county or Greater London Authority, police, fire and the average parish or community charge |
| `average_private_rent_gbp_month`, `rent_change_on_year_pct`, `rent_month` | ONS Price Index of Private Rents: the average monthly rent across all private tenancies, existing ones included, its change on a year earlier, and the month |
| `rent_detached_gbp_month`, `rent_semi_detached_gbp_month`, `rent_terraced_gbp_month`, `rent_flat_gbp_month` | the same average rent by property type |
| `median_price_detached_gbp`, `median_price_semi_detached_gbp`, `median_price_terraced_gbp`, `median_price_flat_gbp` | median price paid per property type, category A sales from `sales_from` to `sales_to`, placed in councils by the ONS postcode lookup; blank under 20 sales |
| `sales_detached`, `sales_semi_detached`, `sales_terraced`, `sales_flat` | the sales behind each median |
| `gross_yield_detached_pct`, `gross_yield_semi_detached_pct`, `gross_yield_terraced_pct`, `gross_yield_flat_pct` | twelve times the rent for the type over the median price for the type, as a percentage; blank where either side is missing |
| `sales_from`, `sales_to` | the first and last month of the sales window |

Limitations: band D is a yardstick, not a home's bill, and English and Welsh
bands rest on different valuation dates (1991 and 2003), so the two countries
should not be compared. The rents are averages across all private tenancies,
not asking rents, and one council's yearly change can swing. The file
has no rent for the City of London or the Isles of Scilly, so those cells
are blank.
A gross yield sets the rents of homes that are let against the prices of
homes that sold, before any cost, so it describes a council and not the
return on any home. The government's council tax table marks Lewes's 2026-27
figure as pending a full council decision.

### `flat-floor-against-street-by-region-era.csv`

One row per region, age band and floor (48 rows). The study is
https://getmovely.co.uk/research/does-a-garden-add-value-to-a-flat

| column | meaning |
|---|---|
| `region` | England and Wales, London, or Outside London |
| `built` | any age, before 1930, 1930 to 1982, or 1983 on, from the certificate's construction age band |
| `floor` | lower ground, ground, upper or top, as the certificate records it |
| `resales` | the flat resales in the cell |
| `median_against_street_pct` | the median percentage by which those sales came in above or below the going rate per square metre on their own street: the median price per square metre of that street's other flat sales in the 24 months before, times the flat's own square metres, with the flat's own sales out of the pool and each year's market drift netted out. Blank under 100 resales |
| `lower_quartile_pct`, `upper_quartile_pct` | the middle half of the same figure |
| `sales_from`, `sales_to` | the first and last month of the sales window |

Limitations: only flats whose certificate records a floor are in it, so a
flat with no certificate or an older one without a floor is absent. A street
needs three other flat sales in the window before any of its flats can be
priced, which leaves out streets with little turnover. The figure is a
distance from a street's own rate, so it says nothing about the level of
prices anywhere.

The study page also publishes what the flats' own for-sale adverts said about
a garden. Those figures are **not in this file and not in this pack**: the
garden label is GetMovely's own reading of advert text, which is not open
data and is never offered under the Open Government Licence.

## Licence and attribution

The tables in this pack are released under the Open Government Licence v3.0,
the licence of the data they are built from:
https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

If you use or republish them, keep the source statements below that apply to
the files you use.

All files except the two home-size files and the sale certificate file rest
on sale records:

> Contains HM Land Registry data © Crown copyright and database right 2026.
> This data is licensed under the Open Government Licence v3.0.

The price per square metre, home-size, new-build, leasehold price gap,
energy rating, sale certificate and flat floor files rest on energy
certificates:

> Contains public sector information licensed under the Open Government
> Licence v3.0: Energy Performance of Buildings Data, England and Wales.
> Energy performance data © Crown copyright, MHCLG Energy Performance of
> Buildings Register.

The two home-size files take every figure from the energy certificate
register and use Price Paid Data only to place a postcode in a district, so
both statements above apply to them.

The council tax and rents file, the regional rows of the energy rating file
and the flat floor file, which sets London apart from the rest, place homes
in councils and regions with the ONS postcode lookup:

> ONS National Statistics Postcode Lookup (August 2026).
> Contains OS data © Crown copyright and database right 2026
> Contains Royal Mail data © Royal Mail copyright and database right 2026
> Source: Office for National Statistics licensed under the Open Government Licence v.3.0

The council tax and rents file also carries:

> Council tax (England): Ministry of Housing, Communities and Local
> Government, Council Tax levels set by local authorities in England 2026 to
> 2027. © Crown copyright. Contains public sector information licensed under
> the Open Government Licence v3.0.
>
> Council tax (Wales): Welsh Government, Council Tax levels: April 2026 to
> March 2027, and StatsWales. Contains public sector information licensed
> under the Open Government Licence v3.0.
>
> Private rents: Office for National Statistics, Price Index of Private
> Rents, UK: monthly price statistics (18 November 2026). Contains public
> sector information licensed under the Open Government Licence v3.0.

### Address data

HM Land Registry names the address data in Price Paid Data as these fields:
postcode, the primary and secondary addressable object names (the house
number or name, and the flat), street, locality, town or city, district and
county. It was processed against Ordnance Survey's AddressBase Premium, which
incorporates Royal Mail's PAF, and the Open Government Licence does not cover
it. In HM Land Registry's words, "Royal Mail and Ordnance Survey permit your
use of Address Data in the Price Paid Data: for personal and/or non-commercial
use; to display for the purpose of providing residential property price
information services", and any other use needs Royal Mail's agreement
(https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads,
read 30 December 2026). The energy certificate register's address fields
carry Ordnance Survey and Royal Mail rights as well.

No address line, no full postcode and no property reference number appears
in any file of this pack, and no row is about a place smaller than a whole
district, postcode district, postcode area, council or region. The only place
labels are district and council names, regions, and the outward half or the
letters of a postcode, used as the name of the group a row counts. District
names and postcodes are among the fields listed above, so if you reuse a file,
check your use of those labels against the terms quoted here.

### How to credit GetMovely

> GetMovely (2026). Housing in England and Wales by district (GetMovely open
> data), version 2026-12. https://getmovely.co.uk

The pack is also archived on Zenodo with a DOI. Cite it as:

> GetMovely (2026). Housing in England and Wales by district (GetMovely open
> data), version 2026-12. Zenodo. https://doi.org/10.5281/zenodo.24762281

A link to the study page you used is welcome.

## Reproducing the figures

Every table is computed from the public releases named above. The method
section of each study page is the specification. Questions and corrections:
hello@getmovely.co.uk.
