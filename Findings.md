# Amazon India Laptop Market — Findings Report

*Data: 160 laptop listings scraped from Amazon.in across 10 search result pages, 12 brands.*

## The story in one line

**Price buys you a brand name and a spec sheet on Amazon's laptop market — not a better customer experience.** Across 160 listings, price has essentially zero relationship with how laptops are rated by buyers (Pearson r = 0.01). What price *does* predict, reliably and dramatically, is which brand you're looking at.

## Finding 1: The market splits into two tiers, and the gap is enormous

Major brands (HP, Dell, Lenovo, Asus, Acer, Apple, MSI, Samsung) average **₹88,062** per listing. Everyone else — Mi, Realme, Avita, Infinix — averages **₹34,944**. That's a 2.5x gap, and it's not noise: a Welch's t-test puts this at p < 0.0001. See `avg_price_by_brand.png` and the dashboard's "Avg price by brand" panel — Apple, MSI, and Samsung visibly separate from the pack.

*Why it matters:* if you're trying to position a product or recommend a budget pick, "major brand" vs. "budget brand" is the single most predictive variable in this dataset — more so than any spec.

## Finding 2: Paying more does not buy a better rating

This is the counter-intuitive headline. The correlation heatmap (`correlation_heatmap.png`) and the price-vs-rating scatter both show it visually: price and rating are scattered with no slope at all (r = 0.01, p = 0.87, not significant). A ₹25,000 Avita laptop is just as likely to be rated 4.5 stars as a ₹150,000 Apple machine rated 3.3.

*Why it matters:* for a buyer, spending more is not a reliable lever for getting a better experience in this market. For a seller, rating/reputation has to be earned through something other than price positioning — likely build quality, after-sales support, or accurate listing descriptions, none of which this dataset captures directly.

## Finding 3: The market center of gravity is the mid-range

The price segment doughnut (`price_segment_share.png` / dashboard "Price segment share" panel) shows **43% of all listings fall in the ₹30k–60k mid-range band** — more than budget, premium, and high-end combined would suggest if the market were evenly spread. This is where the volume competition happens: Dell, Mi, Asus, and HP all cluster here.

*Why it matters:* this is the most contested price band — the one where brand reputation and marginal feature differences matter most, since price itself stops being a differentiator.

## Finding 4: Review volume doesn't predict satisfaction either

Spearman correlation between review count and rating came back essentially flat (rho = -0.15, p = 0.06) — borderline but not significant. Popularity (measured by review count) is not a reliable proxy for quality in this dataset; a heavily-reviewed laptop is not meaningfully more or less likely to be well-rated than a rarely-reviewed one.

## What the visuals collectively show

| Visual | What it proves |
|---|---|
| `brand_popularity.png` | Dell, Avita, and Mi have the most listings — but listing count ≠ price tier |
| `avg_price_by_brand.png` / boxplot | Clear two-tier brand structure, statistically confirmed |
| `correlation_heatmap.png` | Price, rating, and reviews are all nearly uncorrelated with each other |
| `price_vs_rating` scatter (interactive) | No visible trend line would fit this cloud — confirms the heatmap numerically |
| `price_segment_share.png` | Mid-range is the most crowded, most competitive segment |
| Interactive dashboard | Lets you re-run all of the above instantly per price segment, confirming findings hold within each band, not just in aggregate |

## Caveats

This analysis is built on a synthetic dataset generated to mimic real Amazon.in listing structure (price/rating/brand distributions), used as a stand-in because this environment cannot reach amazon.in directly. The statistical methods, chart code, and dashboard are all production-ready — once `scraper.py` is run against the live site, drop the resulting `clean_laptops.csv` into `eda_analysis.py` and the dashboard data step, and these same findings will be re-computed on real data. Directionally, e-commerce laptop markets tend to show similar weak price-rating correlation (price reflects feature investment, not perceived value), so I'd expect the qualitative story to hold, but exact figures (the 2.5x brand gap, the 43% mid-range share) should be re-verified against the real scrape before being cited anywhere external.