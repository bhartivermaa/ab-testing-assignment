# A/B Test Analysis

## Question 1

### Overall (Naive) Difference in Conversion Rate

The overall conversion rate was computed by grouping users by the experiment variant and calculating the mean of the `converted` column.

| Variant | Users | Conversion Rate |
|----------|------:|----------------:|
| Control | 7,136 | 19.82% |
| Treatment | 6,864 | 26.43% |

Naive Lift

Treatment − Control

= 26.43% − 19.82%

= **6.61 percentage points**
### Method

```python
overall = df.groupby("variant").agg(
    users=("user_id","count"),
    conversion_rate=("converted","mean")
)

overall["conversion_rate"] *= 100
```


## Question 2


| Segment     | Control Users | Treatment Users | Control CR | Treatment CR |      Lift |
| ----------- | ------------: | --------------: | ---------: | -----------: | --------: |
| App Store   |           925 |             960 |      8.76% |       20.00% | +11.24 pp |
| Influencer  |           119 |             131 |     23.53% |       16.79% |  -6.74 pp |
| Organic     |          1298 |            2917 |     35.29% |       35.07% |  -0.21 pp |
| Paid Search |          3353 |            1459 |     15.18% |       14.39% |  -0.79 pp |
| Referral    |          1441 |            1397 |     23.46% |       26.27% |  +2.81 pp |

**Segment to distrust its height**

The Influencer segment is not to be trusted.

It has a seemingly large treatment effect of -6.74 percentage points, but only 119 control users and 131 treatment users, making it the smallest segment in the dataset. The sample size is too small to reliably estimate the true treatment effect and the observed difference is not statistically significant (p = 0.241).

## Question 3
**Mix-adjusted Overall Lift**

| Segment                       | Population Weight | Control CR (%) | Treatment CR (%) | Segment Lift (pp) | Weighted Contribution (pp) |
| :---------------------------- | ----------------: | -------------: | ---------------: | ----------------: | -------------------------: |
| App Store                     |            13.46% |           8.76 |            20.00 |            +11.24 |                  **+1.51** |
| Influencer                    |             1.79% |          23.53 |            16.79 |             -6.74 |                      -0.12 |
| Organic                       |            30.11% |          35.29 |            35.07 |             -0.21 |                      -0.06 |
| Paid Search                   |            34.37% |          15.18 |            14.39 |             -0.79 |                      -0.27 |
| Referral                      |            20.27% |          23.46 |            26.27 |             +2.81 |                      +0.57 |
| **Total (Mix-Adjusted Lift)** |          **100%** |                |                  |                   |                **1.63 pp** |

The weighted contribution for each segment is:

*Weighted Contribution=Population Weight×Segment Lift*


Instead of directly comparing overall conversion rates, I first calculated the treatment effect within each acquisition segment.

Each segment's lift was then weighted by that segment's share of the total user population.

The resulting mix-adjusted lift is **1.63 percentage points**

Why is this different from Question 1?

The naive lift compares overall conversion rates without considering that treatment and control contain different proportions of acquisition channels.

The mix-adjusted lift removes this bias by estimating the treatment effect separately within each segment and weighting those effects using each segment's proportion of the overall user population. This provides a fairer estimate of the treatment effect and explains why the adjusted lift (1.63 pp) is substantially smaller than the naive lift (6.61 pp).


## Question 4
**Segment with a Real Positive Effect**

Only the **App Store** segment demonstrates a statistically meaningful positive effect.

Evidence:

Control Conversion Rate = 8.76%
Treatment Conversion Rate = 20.00%
Lift = 11.24 percentage points
p-value = 6.48 × 10⁻¹²

This improvement is statistically significant and supported by a reasonably large sample size (925 control users and 960 treatment users).

None of the remaining segments achieved statistical significance (p > 0.05).

## Question 5
**Treatment Assignment Investigation**

I examined how users were assigned between treatment and control within each acquisition channel.
| Segment     | Control | Treatment |
| ----------- | ------: | --------: |
| App Store   |  49.07% |    50.93% |
| Influencer  |  47.60% |    52.40% |
| Organic     |  30.79% |    69.21% |
| Paid Search |  69.68% |    30.32% |
| Referral    |  50.78% |    49.22% |

A chi-square test of independence returned χ² = 1364.48

p-value = 3.48 × 10⁻²⁹⁴

This indicates that treatment assignment is not independent of acquisition segment.

Organic users were disproportionately assigned to the treatment group, while Paid Search users were disproportionately assigned to the control group.

This imbalance explains why the naive overall lift substantially overestimates the true treatment effect compared with the mix-adjusted estimate.

# Investigation Process
* Loaded and inspected the dataset.
* Verified there were no missing values or duplicate user IDs.
* Computed overall conversion rates for both variants.
* Compared conversion rates separately for every acquisition segment.
* Calculated segment-level treatment lifts.
* Computed the mix-adjusted lift by weighting segment-level effects according to each segment's share of the overall population.
* Performed statistical significance tests for each segment.
* Investigated treatment allocation across acquisition channels using contingency tables.
* Used a chi-square test to verify whether treatment assignment was independent of acquisition segment.
* Initially suspected that the overall improvement represented a universal treatment effect; however, after segment-wise and mix-adjusted analyses, determined that the apparent improvement was largely explained by an imbalance in user assignment across acquisition channels.