# UK betting shops by council (December 2026)

Licensed betting shops and all gambling premises for every council area in England, Scotland and Wales, with mid-2025 population and rates per 100,000 residents.

Published by **[CasinoList15](https://casinolist15.com/)**, an independent guide to gambling in Great Britain. The full analysis, with rankings, maps of the findings and the method, is here:
**https://casinolist15.com/betting-shops-by-council/**

## Key findings

- Westminster has the most licensed betting shops per person in Great Britain (24.5 per 100,000 residents), followed by Liverpool (23.8) and Glasgow City (21.4).
- Glasgow City has 140 licensed betting shops, more than any other council area.
- Scotland has 12.5 betting shops per 100,000 people, England 8.9 and Wales 8.5.
- South Cambridgeshire has one licensed betting shop for 174,641 residents, the lowest rate among ranked councils.
- Including arcades and bingo halls, Great Yarmouth has the most gambling premises per person: 87.2 per 100,000 residents.

## File

`betting-shops-by-council-2026-12.csv` – 350 council areas, one row each.

| Column | Meaning |
|---|---|
| `rank_per_100k` | Rank by betting shops per 100,000 residents. Blank for councils with fewer than 50,000 residents (City of London, Rutland, Isles of Scilly, Na h-Eileanan Siar, Orkney, Shetland), which are listed but not ranked. |
| `council` | Local authority (council) area |
| `nation` | England, Scotland or Wales |
| `residents_mid_2025` | ONS mid-2025 population estimate |
| `betting_shop_licences` | Betting shop premises licences in the Gambling Commission register |
| `betting_shops_per_100k` | Betting shop licences per 100,000 residents |
| `all_gambling_premises` | All gambling premises licences: betting shops, adult gaming centres, family entertainment centres, bingo halls and casinos |
| `all_premises_per_100k` | All gambling premises per 100,000 residents |

## Method

- **Premises:** the Gambling Commission's premises licence register, downloaded on 5 December 2026 (8,865 licensed premises in England, Scotland and Wales).
- **Matching to councils:** each premises postcode was matched to its current local authority with [postcodes.io](https://postcodes.io/), which is built on ONS postcode data. 13 entries with missing or invalid postcodes could not be matched, so the totals in this file are slightly below the register totals.
- **Population:** ONS mid-2025 population estimates for each local authority, from Nomis.
- **Licences are not open shops:** a shop that has closed can keep its licence for a while, so the register shows more betting shops than are trading. The Gambling Commission's industry statistics counted 5,510 trading betting shops at the end of June 2026, against 6,224 betting shop licences in the register. The same gap applies everywhere, so comparisons between areas remain fair.
- Northern Ireland is not covered by the Gambling Commission register.

## Licence and credit

The data in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit it like this:

> Source: CasinoList15 analysis of the Gambling Commission premises licence register (December 2026) and ONS mid-2025 population estimates. https://casinolist15.com/betting-shops-by-council/

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Questions about the data: casinolist15@gmail.com

18+. If gambling is causing you problems, free and confidential support is available at [BeGambleAware.org](https://www.begambleaware.org/) and on the National Gambling Helpline, 0808 8020 133.
