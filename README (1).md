# Cathay Pacific & Cathay Cargo: 2026 Performance Dashboard

A Power BI dashboard covering January to November 2026.

*Unofficial student project. Not affiliated with or endorsed by Cathay.*

## Questions
- How did Cathay Pacific's passenger numbers change month by month?
- How much of its seat capacity was filled?
- How did Cathay Cargo perform?

## Key insights
- **29.3 million** passengers in Jan–Nov, up 12.2% year on year.
- **87.0%** passenger load factor, peaking at 92.2% in March.
- Passengers fell about **13%** from August to September.
- **1.64 million tonnes** of cargo, up 7.8%, with a 59.6% cargo load factor.
- Cargo tonnage was highest in March and lowest in February.

## DAX measures
```
Total Passengers = SUM(Traffic[Passengers])
Load Factor = DIVIDE(SUM(Traffic[RPK_000]), SUM(Traffic[ASK_000]))
Total Cargo Tonnes = SUM(Cargo[Cargo_Tonnes])
Cargo Load Factor = DIVIDE(SUM(Cargo[RFTK_000]), SUM(Cargo[AFTK_000]))
```

## Data
- [Cathay Group traffic releases](https://news.cathaypacific.com/the-cathay-group-releases-traffic-figures-for-november-2026)
- Monthly passenger figures: [flightsmilesandpoints.com](https://flightsmilesandpoints.com/aviation/industry-analysis/cathay-pacific-passenger-statistics/), with yearly totals checked against the official release.
- Cargo figures for April, June, August and October were derived from year-to-date totals.
- ASK and RPK are seat-kilometres offered and flown (in thousands).
- Year-on-year changes are taken from the official release.
- Wikimedia Common: For Taking a Cathay Pacific Boeing 747-8F

## Files
- `data/`: the two CSV files
- `dashboard/`: the Power BI file
- `images/`: dashboard screenshot

## Photo credit
Photo: [Author], Wikimedia Commons, [Licence]. [Link to file page]
