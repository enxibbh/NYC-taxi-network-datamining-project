# Reorganization of New York City's Taxi Network After the January 2025 Manhattan Congestion Pricing Policy

**Author:** Enxi (enxi@umich.edu)
**Course:** SI 671 / 721 Data Mining, Fall 2026
**University of Michigan**

---

## Abstract

On January 5, 2025, the Metropolitan Transportation Authority began charging a toll on vehicles that enter Manhattan south of 60th Street. This is the first cordon-style congestion toll in the United States. In the first month, about 473,053 vehicles entered the CRZ each day (MTA, 2025). Most news reports have focused on three things: how many cars enter the zone, how much money the toll collects, and how fast traffic moves. These numbers are useful, but they do not tell us how the taxi trip network itself changed. When drivers avoid the zone, their trips do not disappear. The trips move to different starting points, ending points, and routes. This project tries to find and describe that change. Specifically, it looks at changes in the spatial distribution of taxi trips, the centrality of different taxi zones, and whether these changes differ across areas inside, along the boundary, and outside the Congestion Relief Zone (CRZ).

The data comes from the New York City Taxi and Limousine Commission (TLC), including yellow and green taxi trip records from 2024 and 2025. After cleaning, approximately 87.6 million trip records were collected and a weekly origin-destination network was constructed over 263 TLC taxi zones. The weekly trip distribution shifted by a factor of 6.6 relative to a pre-policy reference, measured by Jensen-Shannon divergence on yellow taxi pickups. PageRank centrality moved from the Manhattan core and the three major airports toward Brooklyn and Queens. The share of pickups inside the CRZ decreased by 2 percentage points, while the outside zones gained 3.4 percentage points. The changes started around the implementation date but took several months to stabilize.

---

## 1. Problem and Objective

Manhattan south of 60th Street is one of the most congested places in the country. The city tried for decades to charge vehicles entering this area and failed on political grounds. In 2024, the MTA received approval to run a $9 base toll on passenger vehicles that enter the CRZ during peak hours. Yellow and green taxis are subject to a lower fee of $0.75 per trip, while app-dispatched vehicles such as Uber and Lyft are subject to a $1.5 per-trip fee (MTA, 2025). This program went into effect on January 5, 2025.

Much of the early media coverage focused on changes in traffic speed and toll revenue. However, these measures tell us little about how taxi travel patterns across the city have changed. What we want to understand in this project is whether the taxi network changed after the policy was introduced, which areas experienced the most significant changes, and how large these changes were.

Three research questions follow directly from this goal. Each is tied to a specific data mining method.

- **Q1.** Did the weekly spatial distribution of taxi pickups and dropoffs shift after January 5, 2025? Measured with Jensen-Shannon divergence (Lin, 1991) from a pre-policy reference distribution.
- **Q2.** Did the structure of the origin-destination network change? Which zones became more or less central? Did communities of zones reorganize? Measured with weighted PageRank (Page et al., 1999), in-strength, out-strength, and Louvain community detection (Blondel et al., 2008).
- **Q3.** Are the changes concentrated inside the CRZ, at its boundary, or outside? When exactly do the group-level changes start? Measured with a group-wise share analysis using a CRZ classifier derived from the `cbd_congestion_fee` field.

Three robustness checks address the obvious alternative explanations: a new-vendor composition change, year-over-year seasonality, and holiday weeks.

The contribution is not a new algorithm. It is a complete pipeline from 1.5 GB of raw Parquet files to a defensible story about how a real policy reorganized a real urban transportation network, told with methods a data mining course has already covered.

---

## 2. Data

### 2.1 Primary data

The TLC publishes monthly Parquet files of every yellow and green taxi trip (TLC, 2026a). All 48 files covering January 2024 through December 2025 were downloaded for this project, roughly 1.5 GB in total. Yellow (medallion) taxis mostly serve Manhattan, and green (Boro) taxis serve upper Manhattan and the outer boroughs. The two schemas differ slightly. Yellow records `tpep_pickup_datetime` and `Airport_fee`. Green records `lpep_pickup_datetime`, `trip_type` (1 for street-hail, 2 for dispatch), and `ehail_fee`. Each trip row contains the pickup and dropoff timestamps, two TLC zone IDs (`PULocationID` and `DOLocationID` in [1, 265]), distance, fare components, and the new `cbd_congestion_fee` field that TLC added in 2025. Table 1 shows row counts before and after cleaning.

| Taxi × Year | Raw rows | Clean rows | Dropped | Pct |
|---|---:|---:|---:|---:|
| Yellow 2024 | 41,169,720 | 39,972,949 | 1,196,771 | 2.91% |
| Yellow 2025 | 48,722,602 | 46,421,886 | 2,300,716 | 4.72% |
| Green 2024 | 660,218 | 616,741 | 43,477 | 6.59% |
| Green 2025 | 591,375 | 554,972 | 36,403 | 6.16% |
| **Total** | **91,143,915** | **87,566,548** | **3,577,367** | **3.93%** |

*Table 1. Row counts by taxi type and year, before and after cleaning.*

### 2.2 Supporting data

The TLC zone lookup file (TLC, 2026b), a 265-row CSV, was joined to the trip data so that each LocationID carries its borough and zone name. Zone IDs 264 ("Unknown") and 265 ("Outside NYC") hold no usable spatial information, so they are dropped during cleaning.

### 2.3 What the data does not record

One thing worth stating up front, because it shapes almost every method choice that follows: the TLC publishes only the pickup zone and the dropoff zone. The intermediate zones a trip passes through are not recorded. There is no GPS trace, no route, and no time-indexed path. A trip from Astoria to Brooklyn that passes through eight Midtown zones appears in the data as `(PU=7, DO=61)` only. Three consequences follow from this.

First, whether a trip entered the CRZ cannot be reconstructed from geometry. It has to be read directly off the `cbd_congestion_fee` field, which TLC flags on any trip that starts in, ends in, or passes through the CRZ. That field is therefore more authoritative than any geometric guess we could make from PU and DO alone.

Second, the OD network built from this data is a demand graph (where trips start and end), not a flow graph (what roads carry what traffic). When PageRank is applied later, it measures how much a zone attracts and emits trips, not how much vehicle volume physically passes through the zone.

Third, betweenness centrality, which the project plan originally listed as optional, is not meaningful on an OD graph in the usual road-network sense. For this reason the Q2 analysis uses PageRank, in-strength, out-strength, and Louvain communities only.

### 2.4 Cleaning

The following rules were applied as a single combined filter to every raw file:

- Drop rows with null pickup or dropoff zone, or null pickup or dropoff timestamp.
- Drop rows where `PULocationID` or `DOLocationID` is 264 or 265.
- Drop pickups outside the claimed month of the file. Since every file is a 2024 or 2025 file, this rule enforces the 2024–2025 window end-to-end. It also catches TLC's known meter-reset leaks, which occasionally stamp trips with timestamps as old as 2008.
- Drop trips where `dropoff ≤ pickup` or trip duration exceeds 6 hours.
- Drop `trip_distance ≤ 0` or `trip_distance > 100` miles.
- Drop implied speed above 100 mph.

Rows with negative fare amounts were kept. In TLC data these represent refunds and adjustments and carry real economic meaning, so dropping them seemed worse than including them. The `trip_type` column on green files was kept too, even though yellow has no equivalent, because it is useful later for sensitivity checks.

After filtering, 3.9% of raw rows were dropped. Per-rule contributions are in Table 2. The largest rule is `trip_distance ≤ 0` at 2.46%. Most of those zero-distance rows came from a new yellow-taxi vendor in 2025 called Helix (VendorID 7). All 535,901 of Helix's 2025 trips failed this rule and were dropped as a byproduct. That turns out to matter for the robustness analysis in Section 4.4, because it removes a vendor-composition confound before the main analysis even starts.

| Rule | Rows dropped | % of total |
|---|---:|---:|
| `trip_distance ≤ 0` | 2,238,275 | 2.46% |
| `DOLocationID ∈ {264, 265}` | 711,590 | 0.78% |
| `dropoff ≤ pickup` | 562,386 | 0.62% |
| `PULocationID ∈ {264, 265}` | 252,995 | 0.28% |
| Duration > 6 h | 42,042 | 0.05% |
| Speed > 100 mph | 29,588 | 0.03% |
| `trip_distance > 100` | 4,927 | 0.005% |
| Timestamp outside claimed month | 1,046 | 0.001% |
| Exact duplicates (same PU + DO + minute) | 2 | 0.000% |

*Table 2. Per-rule drop counts across all 48 raw files.*

### 2.5 Weekly OD aggregation

After cleaning, the 87.6M trips were aggregated into a weekly origin-destination table with the following schema, which every downstream analysis builds on:

```
week_start, taxi_type, PULocationID, DOLocationID,
trip_count, total_distance, mean_fare, sum_cbd_fee, n_fee_trips
```

Weeks run Monday to Sunday (ISO). A trip is assigned to the week of its pickup. The resulting table has 2,480,997 rows across 105 weeks from January 1, 2024 to December 29, 2025, and occupies 23 MB of Parquet. Row conservation was checked: `sum(trip_count)` equals the post-cleaning total of 87,566,548 exactly. All 105 ISO weeks are present with no gaps. Only two zones (103 Governor's Island and 104 Freshkills Park) never appear, which is plausible given neither is normally served by street-hail taxis.

### 2.6 Validation of the `cbd_congestion_fee` field

The daily share of trips with `cbd_congestion_fee > 0` sits at zero every day in 2024, jumps to about 70% on January 6, 2025, and stabilizes near 72–73% through December 2025 (Figure `p4_02_fee_rate`). This matches the policy start date exactly, which gives us two things: a confirmation that the pipeline handles time correctly, and a validation that the fee field can be used as a one-bit "did this trip enter the CRZ" indicator for the rest of the analysis.

![Figure `p4_02_fee_rate`. Daily share of yellow+green trips with `cbd_congestion_fee > 0`, Jan 2024 through Dec 2025. The vertical line marks January 5, 2025.](figures/p4_02_fee_rate.png)

---

## 3. Methods

### 3.1 Jensen-Shannon divergence for Q1

For each (week, taxi type) pair, two probability distributions over the 263 TLC zones were built: a pickup distribution `P_PU(w, z) = pickups_in_zone / weekly_pickups`, and a dropoff distribution `P_DO(w, z)` defined the same way. The reference distribution is the mean of the weekly distributions over the pre-policy window March 4, 2024 to December 29, 2024 (43 weeks). January and February 2024 are skipped because winter demand is unusually low in those months and would contaminate the baseline. Jensen-Shannon divergence from reference (Lin, 1991) is defined as

$$
\mathrm{JS}(P \| Q) = \tfrac{1}{2}\mathrm{KL}(P \| M) + \tfrac{1}{2}\mathrm{KL}(Q \| M), \quad M = \tfrac{P + Q}{2}
$$

and reported on the natural-log (nats) scale, bounded in [0, log 2]. One useful property of JS is that it decomposes additively over the alphabet, so each zone's contribution to the divergence of a given week has a closed form. That decomposition is what makes it possible to point at the specific zones driving the shift, rather than only reporting a single scalar per week.

### 3.2 Centrality and communities for Q2

For each week, a weighted directed graph `G_w` was built with 263 nodes (one per zone) and an edge `(PU → DO)` with weight equal to the number of trips that week. For each zone in each week, three metrics were computed: weighted in-strength, weighted out-strength, and weighted PageRank with damping 0.85 (Page et al., 1999). The pre-policy window runs February 1 to December 31, 2024 (48 weeks), and the post-policy window runs February 1 to December 31, 2025 (48 weeks). January is dropped from both years: January 2024 is a winter low (Yellow volume 2.87M versus a 2024 monthly mean of 3.37M) and January 2025 is a transition month during which passengers were still adjusting. Dropping the same calendar month on both sides keeps the windows the same length (48 vs 48 weeks) and aligns their seasonal content. Zone-level mean values in each window get a 95% bootstrap confidence interval by resampling weeks with replacement (2000 draws). A zone's change in PageRank counts as confidently non-zero if its pre and post CIs do not overlap.

Community detection used one representative week from each window at the same calendar position (October 7, 2024 and October 6, 2025), which controls for seasonality. The undirected weighted projection (self-loops removed, parallel edges summed) was passed to Louvain (Blondel et al., 2008). Louvain is stochastic, so it was run five times per week and the partition with the highest modularity was kept. The two partitions were compared using Adjusted Rand Index (ARI) and Normalized Mutual Information (NMI).

### 3.3 Data-driven CRZ classifier for Q3

The project plan originally called for a shapefile-based classifier using a centroid test for "south of 60th Street." A simpler approach is possible that uses the `cbd_congestion_fee` field itself. For each zone `z`, define

$$
\mathrm{fee\_rate}(z) = \frac{\#\{\text{post-policy pickups in } z \text{ with } \texttt{cbd\_congestion\_fee} > 0\}}{\#\{\text{post-policy pickups in } z\}}
$$

The empirical distribution of this quantity (Figure `p7_01_fee_rate_hist`) has a very sharp break. Thirty-eight zones sit at `fee_rate ≥ 0.94`, sixteen zones sit in the band `0.40 ≤ fee_rate < 0.90`, and everything else lies below 0.40. The classifier uses three groups:

- **Inside CRZ**: `fee_rate ≥ 0.90`. 38 zones, all of them Manhattan south of 60th Street (West Village, SoHo, East Village, Chelsea, Midtown, Theatre District, Financial District, and so on).
- **Boundary**: `0.40 ≤ fee_rate < 0.90`. 16 zones. Six are Manhattan zones immediately north of 60th Street (Lincoln Square East and West, Central Park, Upper East Side South, Lenox Hill East and West). Five are Brooklyn waterfront zones (DUMBO, Brooklyn Heights, Navy Yard, Columbia Street, Williamsburg South). Three are Queens zones adjacent to Manhattan (LIC / Queens Plaza, East Elmhurst, LaGuardia).
- **Outside**: `fee_rate < 0.40`. 211 zones.

Two features of this classifier are worth flagging. First, no geographic shapefile was used, and the classifier still recovers the geographic definition of the CRZ almost exactly. Second, the three thresholds come from the natural gap in the histogram, not from fitting to any outcome we want to predict later.

![Figure `p7_01_fee_rate_hist`. Empirical distribution of post-policy `fee_rate` per zone (Feb–Dec 2025). The histogram has a clear bimodal structure, with 211 zones below 0.40, 16 zones between 0.40 and 0.90, and 38 zones at 0.90 or above. Dashed lines mark the two thresholds used in the classifier.](figures/p7_01_fee_rate_hist.png)

### 3.4 Robustness

Three alternative explanations for the Section 4 findings were tested.

- **Vendor composition.** Vendor 2 (VeriFone) increased its 2025 trip volume by 21% over 2024. If the Q3 share shift is driven by where those extra VeriFone trips happened to be recorded, rather than by changes in passenger or driver behavior, the shift should weaken or disappear when Vendor 2 is removed. The share comparison was therefore re-run using only Vendor 1 (Creative Mobile Technologies) trips. V1's Feb–Dec volume was essentially flat between 2024 and 2025 (+0.3%).
- **Half-year subset.** The main pre and post windows already share the same calendar months (February through December), so seasonal content is matched. A tighter subset check was still run using only the second half of each year (June–December 2024 vs June–December 2025). If the shift survives on half the data, it is not driven by a specific season.
- **Holiday weeks.** The 14 ISO weeks containing MLK Day, Presidents Day, Memorial Day, Independence Day, Labor Day, Thanksgiving, and Christmas were excluded from both windows, and the shares were recomputed on the remaining weeks.

Weather was not tested formally. The project plan originally called for a NOAA Central Park temperature and precipitation regression. The signal across every other check is large and consistent, so a weather effect big enough to produce it looks unlikely, but the regression itself remains an open test and is listed as a limitation in Section 5.

### 3.5 Tools and reproducibility

All code lives in eight executed Jupyter notebooks (`01_audit.ipynb` through `08_robustness.ipynb`), implemented in Python with Polars (lazy evaluation on Parquet), NetworkX, SciPy, and scikit-learn. The complete pipeline (download, clean, aggregate, three analyses, robustness) runs end-to-end in under ten minutes on a laptop. Intermediate artefacts (cleaned Parquets, weekly OD table, per-zone metrics, CRZ mapping) are saved to `data/clean/`, `data/od_weekly/`, `data/q2_network/`, and `data/q3_crz/`.

---

## 4. Results

### 4.1 Q1: the spatial trip distribution moved by a factor of six

Table 3 summarizes Jensen-Shannon divergence in the pre and post windows for each of the four series. The weekly time series (Figure `p5_01_js_timeseries`) shows the divergence sitting near 0.001 nats throughout the 2024 reference region, jumping sharply in the week of January 6, 2025, and remaining near 0.008 nats through December 2025.

| Series | Pre mean (nats) | Post mean (nats) | 95% CI (post) | Ratio |
|---|---:|---:|:---|---:|
| **Yellow pickup** | 0.00122 | 0.00800 | [0.00719, 0.00891] | **6.6×** |
| Yellow dropoff | 0.00079 | 0.00400 | [0.00333, 0.00469] | 5.1× |
| Green pickup | 0.00988 | 0.01530 | [0.01350, 0.01738] | 1.5× |
| Green dropoff | 0.00464 | 0.00744 | [0.00671, 0.00821] | 1.6× |

*Table 3. Jensen-Shannon divergence from the pre-policy reference. Q1 reference window Mar–Dec 2024 (43 weeks); post window Feb–Dec 2025 (48 weeks). CIs are 95% bootstrap over weeks.*

![Figure `p5_01_js_timeseries`. Weekly Jensen-Shannon divergence from the 2024 reference distribution for each of the four series (yellow PU, yellow DO, green PU, green DO). The vertical line marks January 5, 2025.](figures/p5_01_js_timeseries.png)

The 95% CIs for yellow pickups and dropoffs sit entirely above the pre-policy mean, so the shift is clearly not noise. Green responds about 4× less strongly than yellow, which fits with the fact that green taxis mostly serve outer boroughs where the fee rarely applies.

Decomposing the first post-policy month (February 2025) by zone, the single zone that contributed the most to yellow pickup divergence is JFK Airport (zone 132), whose share fell from 4.75% to 3.43% (a change of −1.32 pp). Second is LaGuardia (3.19% → 2.42%, −0.77 pp), then Central Park, Midtown East, Upper East Side South, and Lincoln Square East. The top ten gainers are mostly outer Queens and Brooklyn zones (Astoria, Jamaica, Sunnyside, Richmond Hill, Elmhurst, Long Island City, Crown Heights North, Bushwick South). Taken together, the top ten gainers plus top ten losers account for 47% of the total divergence. The shift is concentrated in a small number of zones rather than spread evenly across the city, which is a useful finding in itself.

### 4.2 Q2: the network reorganized in a specific pattern

Table 4 lists the top eight PageRank gainers and the top eight losers across the pre-to-post window. All sixteen zones have non-overlapping 95% CIs, so the changes are confidently different from week-to-week noise.

**Gainers (ΔPageRank > 0, relative gain in parentheses):**

| Zone | Borough | Zone name | Pre PR | Post PR | ΔPR | Rel. |
|---:|---|---|---:|---:|---:|---:|
| 130 | Queens | Jamaica | 0.00309 | 0.00467 | +0.00157 | +51% |
| 37 | Brooklyn | Bushwick South | 0.00356 | 0.00508 | +0.00152 | +43% |
| 36 | Brooklyn | Bushwick North | 0.00237 | 0.00342 | +0.00105 | +45% |
| 61 | Brooklyn | Crown Heights North | 0.00566 | 0.00664 | +0.00098 | +17% |
| 76 | Brooklyn | East New York | 0.00504 | 0.00601 | +0.00097 | +19% |
| 198 | Queens | Ridgewood | 0.00208 | 0.00301 | +0.00092 | +44% |
| 14 | Brooklyn | Bay Ridge | 0.00363 | 0.00453 | +0.00090 | +25% |
| 82 | Queens | Elmhurst | 0.00253 | 0.00342 | +0.00089 | +35% |

**Losers (ΔPageRank < 0):**

| Zone | Borough | Zone name | Pre PR | Post PR | ΔPR | Rel. |
|---:|---|---|---:|---:|---:|---:|
| 1 | EWR | Newark Airport | 0.01030 | 0.00627 | −0.00403 | −39% |
| 132 | Queens | JFK Airport | 0.01136 | 0.00793 | −0.00343 | −30% |
| 236 | Manhattan | Upper East Side North | 0.02697 | 0.02381 | −0.00317 | −12% |
| 138 | Queens | LaGuardia Airport | 0.01014 | 0.00726 | −0.00288 | −28% |
| 239 | Manhattan | Upper West Side South | 0.01833 | 0.01607 | −0.00226 | −12% |
| 238 | Manhattan | Upper West Side North | 0.01581 | 0.01375 | −0.00206 | −13% |
| 142 | Manhattan | Lincoln Square East | 0.01800 | 0.01600 | −0.00199 | −11% |
| 237 | Manhattan | Upper East Side South | 0.02544 | 0.02351 | −0.00193 | −8% |

*Table 4. Top eight gainer and top eight loser zones by change in weighted PageRank, yellow taxi.*

The pattern is very clean. Every top-eight gainer is outside Manhattan, split between Brooklyn and Queens. Every top-eight loser is either one of the three major airports or a Manhattan zone sitting at the northern edge of the CRZ (Upper East Side, Upper West Side, Lincoln Square). The three airports lost 28–39% of their relative centrality.

Louvain community detection on the October 2024 and October 2025 undirected projections produced 9 communities (modularity 0.200) and 7 communities (modularity 0.207), respectively. The Adjusted Rand Index between the two partitions is **0.796**, and the Normalized Mutual Information is **0.706**. These values are high, which means the overall community structure stayed stable, but not perfectly identical. The main difference is that the two Manhattan sub-communities present in October 2024 merged into one more compact CRZ-core community in October 2025, while the outer-borough communities stayed similar. That change is consistent with the PageRank pattern. Manhattan's interior lost its internal distinctions and collapsed into a single core, while the outer boroughs each became more individually central.

### 4.3 Q3: the effect is concentrated in exactly the expected place, and starts gradually

Applying the CRZ classifier from Section 3.3, Table 5 compares pre and post pickup share by group.

| Group | Pre share | Post share | Δ (pp) | Absolute growth |
|---|---:|---:|---:|---:|
| **Inside CRZ** (38 zones) | 58.9% | 57.0% | **−1.89** | +12% |
| **Boundary** (16 zones) | 18.6% | 17.2% | **−1.48** | +6% |
| **Outside** (211 zones) | 22.5% | **25.8%** | **+3.37** | **+33%** |

*Table 5. Share of weekly yellow pickups by CRZ group. Pre: Feb–Dec 2024. Post: Feb–Dec 2025.*

Every group grew in absolute terms because overall yellow volume increased, mostly from VeriFone's reporting expansion in 2025. The meaningful number is the relative one. Outside grew more than 5× as fast as Inside and Boundary, and 3.4 percentage points of relative share moved from Inside and Boundary to Outside. The dropoff side behaves the same way (Inside −1.57 pp, Boundary −1.18 pp, Outside +2.74 pp). Both marginals shift outward. That pattern is consistent with an increase in Outside-to-Outside trips, but marginal shares alone do not pin down the joint OD distribution. The same marginal pattern could also arise from, say, fewer Inside-to-Inside trips and more Outside-to-Inside trips, or any mix that satisfies both row sums and column sums. Testing which combination is actually happening requires analyzing the joint `(PU group, DO group)` distribution. Section 5.3 lists this joint analysis as a specific follow-up.

PageRank changes grouped by CRZ (Figure `p7_03_pagerank_box`) support the same conclusion at the centrality level. Mean per-zone ΔPageRank is −0.000345 (CI [−0.000551, −0.000155]) for Inside, −0.000729 (CI [−0.001247, −0.000277]) for Boundary, and +0.000119 (CI [+0.000030, +0.000196]) for Outside. All three CIs exclude zero. Inside and Boundary overlap each other (both CIs lie in the band roughly −0.000551 to −0.000277), so these two groups are not statistically distinguishable from each other, but both are clearly separated from Outside, whose CI is entirely positive. Only 34% of Inside zones gained PageRank against 75% of Outside zones.

![Figure `p7_03_pagerank_box`. Per-zone ΔPageRank distribution by CRZ group. Box shows IQR with median line, whiskers extend to 1.5× IQR, individual zones shown as dots. Inside and Boundary are both negative-skewed; Outside is positive-skewed.](figures/p7_03_pagerank_box.png)

The one unexpected result lies in the timing. Figure `p7_04_onset` plots the weekly CRZ-group pickup share from October 2024 through December 2025 at a one-week resolution. In the first weeks after January 5, 2025, the Inside share barely moves. It stays near its December 2024 level of 57–60% through January, February, and March. The first week in which Inside drops below 57% is April 28, 2025, and the sharpest fall happens through May (dropping to 54.5% in the last week). From June onward the Inside share settles near 56–57% and the Outside share near 26–27%, with Jun–Dec 2025 means of 56.6% and 26.4% respectively, matching the Feb–Dec 2025 averages in Table 5. The curve is not a step function.

![Figure `p7_04_onset`. Weekly pickup share by CRZ group, Oct 2024 through Dec 2025. The dashed vertical line marks January 5, 2025, and the shaded region marks the Jan–May 2025 transition. Inside stays near its December 2024 level through January, February, and March, drops in late April and May, and stabilizes near 56–57% from June onward.](figures/p7_04_onset.png)

Why would the JS divergence in Q1 jump sharply at the policy date, while the spatial redistribution across CRZ groups unfolds over several months? The most likely explanation is a resolution difference. Q1's JS divergence operates on the 263-dimensional zone-share vector, so any small reshuffling between zones moves it, including reshuffling that happens inside a single CRZ group. The Q3 share collapses those 263 zones into three bins, so a shift from (for example) Midtown East to West Village stays inside the Inside bin and the Inside total does not change. Fine-grained reshuffling registers in Q1 before the coarse share picks it up, and part of the coarse-grained shift appears to be a behavioral change that took months to settle. A conventional diff-in-diff with a single post-period indicator would collapse these two time scales into one average, but an event-study DID with time-bin interactions on the CRZ-group share could capture the dynamic directly. Section 5.3 lists this as a specific follow-up.

### 4.4 Robustness

Table 6 redoes the Q3 comparison under three alternative rules.

| Test | Inside Δ (pp) | Boundary Δ (pp) | Outside Δ (pp) |
|---|---:|---:|---:|
| Original (all vendors) | −1.99 | −1.48 | +3.47 |
| **Vendor 1 only** | **−3.72** | −1.24 | **+4.96** |
| Vendor 2 only | −1.64 | −1.50 | +3.14 |
| Half-year subset (Jun-Dec 2024 vs Jun-Dec 2025) | −2.35 | −1.47 | +3.81 |
| Original minus 14 holiday weeks | −1.88 | −1.46 | +3.33 |

*Table 6. CRZ group share change under alternative inclusion rules.*

The V1-only result is the most important row. If VeriFone's 21% volume growth were driving the finding, removing VeriFone should weaken the shift. Instead the shift nearly doubles (Inside −3.72 pp against −1.99 pp). The reason is that VeriFone's expansion was slightly tilted toward Inside and Boundary zones, so including VeriFone actually dampens what Vendor 1 alone shows. Either way, the vendor-composition confound is ruled out: the behavioral shift is still there, and arguably stronger, in the vendor whose trip count did not change year over year.

The half-year subset gives a slightly stronger result than the original (−2.35 pp against −1.99 pp Inside), which is the opposite of what a seasonal confound would produce. Holiday-week removal moves each number by about 0.1 pp. None of the three alternative explanations is consistent with the observed pattern.

---

## 5. Conclusions and Follow-Up

### 5.1 What the results support

Three findings hold up with high confidence.

- **Q1.** The weekly spatial distribution of taxi pickups and dropoffs across 263 TLC zones changed by a factor of 6.6 relative to the 2024 baseline (yellow pickup JS divergence). The 95% CIs for pre and post means do not overlap, and the shift is concentrated in a small set of zones.
- **Q2.** The centrality rankings reorganized in a geographically coherent pattern: Brooklyn and Queens outer-borough zones gained PageRank, while Manhattan core and the three airports lost it. Community detection shows that Manhattan's internal sub-structure collapsed into one more compact CRZ-core community, which is consistent with the PageRank pattern.
- **Q3.** Inside CRZ zones lost 1.9 percentage points of pickup share while Outside zones gained 3.4 percentage points. The effect holds after removing VeriFone's expansion (actually becomes stronger on V1-only data), after restricting to the H2 subset of each year, and after dropping all U.S. holiday weeks.

One less-expected finding is worth repeating. The spatial shift starts near the policy date but needs about five months to stabilize, while the statistical fee-flag jumped on the first working day. Separating "the fee turned on" from "people and drivers rearrange where trips happen" matters for how the policy's effectiveness should be read. Someone evaluating the CBDTP two weeks after launch would have seen a lot of fees collected and very little spatial change, and might have concluded the policy was only a revenue tool. By June the spatial reorganization was clearly visible.

### 5.2 Limitations

Several limitations are worth being explicit about, because each points to a specific thing a follow-up could do better.

- **Weather was not formally tested.** The project plan listed a NOAA Central Park temperature and precipitation regression and that regression was not run. The signal across every other robustness check is large and consistent, so a weather effect big enough to produce the pattern looks unlikely, but the regression itself remains an open test.
- **No path data.** The TLC records only pickup and dropoff zones. Any claim about "where trips went" is a claim about origins and destinations, not about routes. Whether a trip entered the CRZ is read from the `cbd_congestion_fee` field, not reconstructed from geometry.
- **The classifier uses an outcome-adjacent variable.** The CRZ group assignment is derived from the same `cbd_congestion_fee` field whose weekly share also drives the JS divergence in Q1. The classifier was cross-validated against the geographic definition of the CRZ (it matches exactly for Manhattan south of 60th Street), and the Q3 outcome is a pickup count, not a fee count, so no direct circularity exists. A stricter version would still use a shapefile-derived classifier as a second check.
- **Yellow bias.** Q2 and Q3 restrict the main analysis to yellow taxis. Green is only 1.4% of volume and its JS response is 4× weaker, so adding it would mostly add noise, but a full-sample version is a natural extension.
- **Pre-window length.** The Q1 reference uses 43 weeks and the Q2 / Q3 pre window uses 48 weeks, matched one-to-one against 48 post weeks. Any interrupted time series analysis would want a longer pre window than that.

### 5.3 Specific follow-up studies

Each of these is a natural follow-up paper.

- **Weather regression.** Regress weekly JS divergence on Central Park temperature and precipitation and re-estimate the policy effect in the residual.
- **Taxi versus for-hire-vehicle (FHV) comparison.** The TLC also publishes FHV trip records for Uber, Lyft, and Via. FHV drivers face a different per-trip fee ($1.50 instead of $0.75) and are better instrumented. A joint analysis across taxi and FHV would show whether the spatial shift in taxis is actually displaced demand (people switching to FHV) rather than displaced trips.
- **Joint OD distribution.** Section 4.3 shows that Inside pickup share and Inside dropoff share both drop by similar amounts, but marginal shares do not identify the joint OD distribution. Building a 3×3 or 263×263 OD contingency table pre vs post and examining which cells gained or lost would tell whether Outside-to-Outside trips actually increased, whether Inside-to-Outside crossings replaced Inside-to-Inside ones, or some mix.
- **Interrupted time series / event-study DID.** Fit an event-study DID with a time-bin dummy interacted with the CRZ group on weekly pickup share, which directly estimates the dynamic path of the policy effect. This would turn the qualitative "slow onset" finding in Section 4.3 into a quantitative statement about how long adjustment takes. A simpler ITS with a level and slope change at January 5, 2025 is a reasonable first cut.
- **Fare distribution.** The `total_amount` field was not used in this project. The policy added a flat fee per trip, which should compress the relative fare distribution more for short trips than for long trips. A Lorenz-curve comparison pre vs post would test whether fare equity changed.
- **Shapefile-based CRZ check.** Re-run the Q3 analysis using the official TLC taxi-zone shapefile centroid test and report whether any zone changes group.

---

## 6. Individual Contributions

This is a solo project. Enxi was responsible for selecting the topic, writing the proposal, downloading the 48-file dataset, writing all eight analysis notebooks, interpreting the results, and drafting this report.

---

## 7. AI Usage

Anthropic's Claude Code was used as a collaborator throughout the project. The uses are listed below in the order they occurred.

- **Code writing.** Claude wrote the per-file cleaning function, the weekly OD aggregation, the Jensen-Shannon per-zone decomposition, the weekly PageRank loop, and the Louvain plus ARI/NMI code. Every notebook was reviewed by hand. All design decisions (keeping negative fare amounts, dropping zones 264 and 265, using Monday-based ISO weeks, the two CRZ thresholds) were made by the author and not delegated.
- **Analysis gap checks.** Claude flagged two problems that would otherwise have been missed. First, the yellow 2025 data contains a new vendor (Helix) whose trips might bias results, which prompted the full Section 4.4 robustness analysis and also led to the later realization that cleaning had already dropped Helix entirely. Second, Claude pointed out that TLC data has no path information, which changes how PageRank should be interpreted on an OD graph. Both points appear in the report as methodological notes.
- **Sanity checks on intermediate results.** Claude cross-checked each notebook's execution outputs against expectations (row conservation, week coverage, zone coverage, fee-rate onset date) and flagged mismatches.
- **Writing.** Claude drafted the first version of this report following an author-specified structure and style. Each section was then revised by hand for accuracy and style.

Claude was not used to decide which research question to pursue, to interpret the policy itself, or to choose the thresholds in the CRZ classifier. The 0.40 and 0.90 cutoffs came from the shape of the empirical histogram, not from a model.

---

## 8. References

Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *Journal of Statistical Mechanics: Theory and Experiment*, 2008(10), P10008. https://doi.org/10.1088/1742-5468/2008/10/P10008

Lin, J. (1991). Divergence measures based on the Shannon entropy. *IEEE Transactions on Information Theory*, 37(1), 145–151. https://doi.org/10.1109/18.61115

Metropolitan Transportation Authority. (2025, February 24). *Bridges and Tunnels Committee Meeting – February 2025* [Document 165006]. MTA. https://www.mta.info/document/165006

New York City Taxi and Limousine Commission. (2026a). *TLC Trip Record Data (Yellow and Green Taxi), January 2024 – December 2025* [Data files, Parquet]. https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

New York City Taxi and Limousine Commission. (2026b). *Taxi zone lookup table* [Data file]. https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

Page, L., Brin, S., Motwani, R., & Winograd, T. (1999). *The PageRank citation ranking: Bringing order to the web* (Technical Report No. 1999-66). Stanford InfoLab.

---

## Appendix A. Supplementary Figures

Five figures appear in the body (`p4_02_fee_rate`, `p7_01_fee_rate_hist`, `p5_01_js_timeseries`, `p7_03_pagerank_box`, `p7_04_onset`). The remaining figures, stored in `figures/`, support the discussion but are not required to follow the main argument.

- `p4_01_daily_volume.png`: daily yellow+green trip volume, Jan 2024 – Dec 2025.
- `p4_03_borough_share.png`: borough-level pickup share pre vs post, companion to Section 4.3.
- `p4_04_yellow_vs_green.png`: yellow vs green daily volume and fee rate, context for Section 4.1.
- `p4_05_dow_hour.png`: day-of-week × hour pickup heatmap, pre vs post vs difference.
- `p5_02_zone_contrib.png`: top 10 gainer and loser zones, yellow pickups Feb 2025 vs reference.
- `p5_03_borough_js.png`: borough-rolled JS divergence and borough share time series.
- `p6_01_pagerank_delta.png`: top 15 gainer + loser zones by ΔPageRank (companion to Table 4).
- `p6_02_pagerank_timeseries.png`: weekly PageRank of top 4 gainers and top 4 losers.
- `p7_02_group_volume.png`: yellow weekly pickups by CRZ group, absolute and share.
- `p8_01_v1_vs_all.png`: V1-only vs all-vendor group share comparison (companion to Table 6).

## Appendix B. Reproducibility

All code lives in the project repository under the project root:

```
01_audit.ipynb        raw data audit (schema, nulls, ranges, duplicates)
02_cleaning.ipynb     apply 10 filter rules, unify yellow + green schemas
03_aggregate.ipynb    build weekly_od.parquet and per-zone side tables
04_exploratory.ipynb  four sanity plots and two diagnostic plots
05_q1_jsd.ipynb       Q1 Jensen-Shannon analysis
06_q2_network.ipynb   Q2 centrality and community detection
07_q3_spatial.ipynb   Q3 CRZ classifier and group share analysis
08_robustness.ipynb   vendor, seasonality, and holiday checks
```

Intermediate artefacts are saved under `data/clean/`, `data/od_weekly/`, `data/q2_network/`, and `data/q3_crz/`. The entire pipeline runs end-to-end on 1.5 GB of raw Parquet in under 10 minutes on a laptop.
