# Marketing Measurement & Optimization
### From Marketing Effectiveness to Strategic Investment Decisions

**Custom Bayesian MMM | Predictive Intelligence | Channel Response Dynamics | Strategic Budget Optimization**

## Executive Summary

**How can marketing leaders generate greater business value from their investments, not simply spend more?**

This project demonstrates how advanced Marketing Mix Modeling (MMM) can transform marketing measurement into practical investment decisions.

Using 208 weeks of simulated marketing data, we developed an integrated framework combining **Custom Bayesian MMM, Time-Series Predictive Refinement, Channel-Specific Response Modeling, and Business-Informed Budget Optimization**.

The framework connects historical marketing effectiveness with marginal investment opportunities and forward-looking business planning.

### Key Achievements

| Dimension | Key Result | Business Value |
|---|---|---|
| Weekly Model Performance | **8.43% MAPE / 0.928 R²** | Strong historical revenue alignment |
| Quarterly Model Performance | **2.68% MAPE / 0.994 R²** | Supports analysis at strategic planning horizons |
| Marketing Effectiveness | **$49.9M modeled media contribution (13.16%)** | Quantifies estimated paid-media effectiveness |
| Response Dynamics | **TV S-shaped response / 9.86x peak mROAS** | Reveals channel-specific investment opportunities |
| Historical Optimization | **+$8.54M modeled media revenue (+17.1%)** | Improves modeled returns without additional spending |
| Forward-Looking Planning | **+$49K modeled Q4 revenue** | Connects measurement with practical campaign planning |

*Results are based on simulated data. Predictive accuracy reflects in-sample evaluation, and modeled optimization outcomes are not experimentally validated incremental revenue.*

---

## 1. The Business Challenge
### Driving Sustainable Growth Through Smarter Marketing Investment

Marketing leaders face increasing pressure to deliver business growth while managing limited budgets, fragmented customer journeys, and rising expectations for measurable returns.

Three fundamental challenges shape marketing investment decisions:

1. **Investment Accountability:** How much revenue does marketing contribute beyond underlying consumer demand, seasonality, and other business drivers?

2. **Investment Efficiency:** How should budgets be allocated across channels with different response patterns, saturation levels, and marginal returns?

3. **Growth Planning:** How can marketing leaders balance short-term revenue opportunities with longer-term demand creation while accounting for campaign timing and practical business constraints?

Traditional performance metrics and historical ROAS provide useful information, but they do not fully explain how marketing effectiveness changes with investment or where the next dollar should go.

**The opportunity is to move beyond measuring past performance toward making smarter, evidence-informed investment decisions.**

---

## 2. The Solution
### An Integrated Marketing Measurement & Optimization Framework

We developed a custom measurement architecture connecting three complementary capabilities.

**1. Marketing Effectiveness Measurement**

A custom Bayesian MMM estimates channel-level revenue contribution, advertising carryover, and saturation effects using business-informed priors and posterior inference.

**2. Predictive Intelligence**

Time-series residual adjustments capture additional historical demand patterns while preserving the frozen Bayesian measurement layer.

**3. Strategic Investment Optimization**

Channel-specific response curves, marginal ROAS, and practical business constraints translate measurement estimates into investment scenarios.

**Measurement → Predictive Intelligence → Investment Decisions**

### Measurement Architecture at a Glance

![Marketing Measurement Architecture](outputs/Finalized_Model_Architecture.png)

### Progressive Model Development

The framework was developed through six stages:

1. **Measurement Assessment:** Evaluate data quality, demand seasonality, media activity, and business controls.
2. **Bayesian Model Development:** Build a custom joint Bayesian MMM incorporating Adstock, Hill Saturation, and channel-specific ROAS priors.
3. **Model Diagnostics & Sensitivity:** Evaluate MCMC convergence, response specifications, Adstock assumptions, and ROAS Prior Sensitivity.
4. **Predictive Refinement:** Incorporate holiday effects, observed demand shocks, and AR(1) residual adjustments.
5. **Marketing Effectiveness Readout:** Analyze channel contribution, response curves, marginal ROAS, and investment saturation.
6. **Investment Optimization:** Evaluate historical budget reallocation and forward-looking Q4 investment planning.

This progressive approach prioritizes **measurement credibility, predictive performance, and practical business relevance**, rather than optimizing a single statistical metric.

### Data & ROAS Prior Foundations

**Dataset**

The project uses Meta Robyn's publicly available `dt_simulated_weekly` dataset, comprising 208 weeks of simulated revenue, media investment, and business activity data.

The dataset provides a controlled environment for developing advanced MMM techniques without relying on confidential advertiser information.

- **Source:** [Meta Robyn GitHub Repository](https://github.com/facebookexperimental/Robyn)
- **Dataset Documentation:** [Robyn Simulated Weekly MMM Data](https://rdrr.io/cran/Robyn/man/dt_simulated_weekly.html)

**Business-Informed ROAS Priors**

Channel-specific ROAS priors were developed using publicly available marketing effectiveness research and business judgment.

| Channel | Initial ROAS Prior Mean | Primary Reference |
|---|---:|---|
| TV | 6.0x | Profit Ability 2, Keen Decision Systems |
| OOH | 4.0x | Profit Ability 2, Keen, Analytic Partners |
| Print | 3.0x | Profit Ability 2, Conservative Business Judgment |
| Facebook | 2.9x | Cassandra, Common Thread Collective |
| Search | 4.5x | Cassandra, Common Thread Collective |

**Reference Research**

- [Profit Ability 2](https://www.thinkbox.tv/research/thinkbox-research/profit-ability-2-the-new-business-case-for-advertising)
- [Keen Decision Systems](https://keends.com/)
- [Analytic Partners](https://analyticpartners.com/)
- [Cassandra](https://cassandra.app/)
- [Common Thread Collective](https://commonthreadco.com/)

These references informed initial prior hypotheses rather than serving as directly transferable channel-level ground truth.

Published Profit ROI, marginal ROI, and incremental revenue ROAS represent different measurement concepts and were not treated as interchangeable.

The final Bayesian model was evaluated through posterior diagnostics, prior sensitivity, predictive performance, and business plausibility.

---

## 3. Model Performance
### Strong Predictive Accuracy at Business Planning Horizons

While Marketing Mix Modeling is primarily designed to measure marketing effectiveness and support investment optimization rather than short-term forecasting, reliable revenue estimation remains essential for informed business decisions.

The final architecture combines Bayesian MMM with separate predictive adjustments to improve historical revenue alignment while preserving channel-level attribution.

| Evaluation Level | MAPE | R² |
|---|---:|---:|
| Bayesian MMM | 10.28% | 0.8722 |
| Final Weekly Model | **8.43%** | **0.9280** |
| Final Quarterly Aggregation | **2.68%** | **0.9940** |

### Weekly Model Performance

![Final Model Performance](outputs/final_model_performance.png)

### Quarterly Model Performance

![Quarterly Model Accuracy](outputs/quarterly_model_accuracy.png)

**Strategic Insight**

The model achieves strong historical revenue alignment at both weekly and quarterly levels.

Quarterly MAPE of **2.68%** is particularly relevant for strategic marketing planning, where investment decisions are often evaluated over longer business cycles rather than individual weeks.

**Business Implication:** Strong quarterly alignment supports the framework's usefulness for evaluating marketing investment scenarios, while measurement validity and channel-level attribution remain separate considerations.

*Performance metrics are based on in-sample evaluation and should not be interpreted as independent forecast validation.*

---

## 4. Revenue Decomposition
### Understanding What Drives Business Performance

Strong predictive performance establishes a foundation for understanding historical revenue. The next question is equally important:

**What drives business revenue, and how does marketing contribute alongside underlying consumer demand?**

### Overall Revenue Drivers

Across 208 weeks, the business generated approximately **$379.0M in revenue**.

The model separates underlying demand, seasonal patterns, paid media, owned marketing activities, and business events to provide a comprehensive view of revenue performance.

![Total Revenue Decomposition](outputs/total_revenue_decomposition.png)

**Key Findings**

- **Underlying Demand:** Approximately $206.6M in adjusted baseline revenue.
- **Seasonality:** $101.3M in gross modeled revenue variation.
- **Paid Media:** $49.9M in estimated revenue contribution, representing 13.16% of historical revenue.
- **Owned Marketing:** $11.1M in gross newsletter-related variation.
- **Business Events & Demand Effects:** Additional modeled contributions from events, holidays, and observed demand shocks.

*Seasonality and newsletter figures represent gross zero-out variation, not independently established incremental revenue.*

### Yearly Business Performance

The yearly decomposition reveals an important shift in business performance.

![Yearly Revenue Decomposition](outputs/yearly_revenue_decomposition.png)

In 2018, estimated paid-media contribution declined by approximately 18%, while total business revenue increased slightly.

This divergence raises an important question:

**Was the change driven by lower marketing investment, shifting channel efficiency, or stronger underlying demand?**

### From Revenue Drivers to Channel Effectiveness

To investigate, we compare historical media investment with estimated channel-level revenue contribution.

![Yearly Media Investment and Contribution](outputs/yearly_media_investment_contribution.png)

**Strategic Finding**

In 2018, marketing spending declined by 41.9%, while estimated media revenue declined by only 18.1%. Overall modeled ROAS consequently increased by approximately 40.8%.

This highlights the trade-off between total marketing contribution and average investment efficiency.

**Business Implication:** Understanding revenue drivers and channel-level performance provides the foundation for evaluating marginal returns and identifying more effective investment opportunities.

---

## 5. Marketing Effectiveness & Response Dynamics
### Understanding How Channel Returns Change with Investment

The frozen Bayesian MMM estimates approximately **$49.9M in modeled paid-media revenue contribution**, representing 13.16% of the $379.0M historical revenue.

However, historical contribution and average ROAS alone do not determine where additional investment should go.

We therefore examine how each channel responds to additional spending and how marginal returns change as investment increases.

### 5.1 Channel-Specific Revenue Response

Rather than imposing a single response shape across all channels, the model incorporates channel-specific Hill saturation behavior.

![Channel Response Curves](outputs/channel_response_curves_95CI.png)

**Key Findings**

- **TV:** Demonstrates a distinctive S-shaped response (Hill Slope 1.50), with an initial investment-building phase followed by stronger response and eventual saturation.
- **Facebook:** Exhibits a near-concave response (Hill Slope 1.06).
- **OOH, Print & Search:** Follow concave response patterns with progressively diminishing returns.

These differences demonstrate why marketing investment strategies should reflect channel-specific response characteristics rather than a uniform saturation assumption.

### 5.2 Marginal ROAS: Where Should We Invest Next?

Response curves explain how revenue changes with investment. Marginal ROAS translates those changes into the expected return from the next marketing dollar.

![Channel Marginal ROAS](outputs/channel_mroas_curves_tv_peak.png)

**Key Findings**

- **TV:** Peak marginal ROAS reaches **9.86x**, with reference mROAS of 7.40x.
- **OOH:** Reference mROAS of approximately **0.99x**, indicating limited additional investment headroom at the modeled reference spending level.
- **Print:** Reference mROAS of 2.49x.
- **Facebook:** Reference mROAS of 2.32x.
- **Search:** Reference mROAS of 2.67x.

### Strategic Insight: Reach vs. Frequency

The contrasting response patterns between TV and OOH raise an important upper-funnel investment hypothesis:

**Expanding audience reach may create greater revenue opportunities than repeatedly increasing exposure within an already concentrated audience.**

Although the dataset does not directly measure reach and frequency, the modeled response dynamics provide a foundation for evaluating this business hypothesis.

**Business Implication:** Channel-specific response modeling can identify where additional investment may generate greater value and where saturation begins to limit growth opportunities.

---

## 6. Seasonality, Attribution & Measurement Sensitivity
### Understanding the Relationship Between Marketing and Consumer Demand

One of the most important findings emerged from the Fourier seasonality sensitivity analysis.

| Model Specification | Estimated Media Contribution |
|---|---:|
| With Fourier Seasonality | 13.93% |
| Without Fourier Seasonality | 58.33% |
| Difference | **+44.4 percentage points** |

Removing seasonality substantially increased the revenue attributed to paid media.

This demonstrates how strongly estimated media contribution can depend on the treatment of underlying seasonal demand.

### Strategic Insight: Potential Media–Seasonality Amplification

Marketing campaigns frequently coincide with periods of elevated consumer demand.

The observed attribution sensitivity raises a business hypothesis that media activity may amplify seasonal demand rather than operate independently of it.

However, the analysis does not directly estimate a causal media–seasonality interaction or independently validate a synergy effect.

**Business Implication:** Marketing effectiveness should be interpreted within the broader context of consumer demand, seasonality, and measurement uncertainty.

---

## 7. Strategic Budget Optimization
### Translating Marketing Measurement into Investment Decisions

The framework evaluates two complementary investment scenarios.

### Scenario 1: Historical Budget Optimization

**Business Question:** Could the historical marketing budget have generated greater revenue through a different channel allocation?

Using the same **$14.53M total media budget**, the optimization identified:

- **+$8.54M in additional modeled media revenue**
- **+17.1% improvement in modeled media revenue**
- Significant budget reallocation from OOH toward TV
- Relatively stable digital media allocation

![Historical Budget Optimization](outputs/Scenario1_Budget_Optimization.png)

**Strategic Finding:** The largest modeled opportunity came from rebalancing upper-funnel investment toward channels with stronger marginal returns.

### Scenario 2: Forward-Looking Q4 CY2019 Planning

**Business Question:** How should the remaining Q4 marketing budget be allocated to maximize year-end revenue?

The scenario integrates:

- Actual Q4 performance through November 11, 2019
- Historical seasonal spending patterns
- A three-week TV campaign flighting strategy
- Channel-specific investment constraints
- Bayesian posterior uncertainty

With a fixed remaining budget of **$234.5K**, optimization increased modeled full-quarter revenue from approximately **$35.70M to $35.75M**.

**Estimated additional revenue: $49K (+0.14%).**

![Forward-Looking Q4 Optimization](outputs/forward_looking_q4_optimization.png)

### Strategic Insight: Optimization Does Not Always Require Large Changes

The relatively modest Q4 improvement illustrates how investment opportunities depend on the starting budget, campaign timing, remaining planning horizon, and practical constraints.

A smaller modeled improvement can still provide useful decision evidence when the baseline allocation is already relatively efficient.

**Business Implication:** Effective optimization requires both quantitative modeling and informed business planning.

---

## 8. Strategic Implications
### From Measurement to Better Business Decisions

This project highlights four principles for effective marketing investment management.

**1. Measurement Should Inform Decisions, Not Just Reporting**

Marketing effectiveness becomes more valuable when it guides marginal investment and channel allocation.

**2. Channel Response Matters More Than Historical ROAS Alone**

Understanding saturation, carryover, and marginal returns helps identify where additional investment may generate greater value.

**3. Business Context Improves Investment Planning**

Campaign timing, seasonal demand, reach and frequency considerations, and practical constraints are essential to translating model outputs into business decisions.

**4. Measurement Governance Builds Decision Confidence**

Progressive model development, sensitivity analysis, frozen measurement artifacts, and transparent assumptions establish a disciplined foundation for investment planning.

### Final Perspective

**The ultimate value of Marketing Measurement is not in claiming absolute certainty, but in establishing a disciplined framework for making better investment decisions.**

---

## 9. Model Scope & Limitations

This portfolio uses the Meta Robyn simulated weekly dataset covering 208 weeks.

The project demonstrates a custom Bayesian measurement and optimization framework, but several distinctions remain important:

- **Simulated Data:** Results demonstrate analytical methodology rather than measured performance for a real advertiser.
- **Predictive Validation:** Final predictive accuracy reflects in-sample evaluation, not independent forecast validation.
- **Causal Incrementality:** Channel contribution estimates have not been independently calibrated through lift or geo experiments.
- **Model Sensitivity:** Attribution varies with prior assumptions and seasonality specifications.
- **Optimization Uncertainty:** Modeled investment opportunities depend on estimated response functions, business constraints, and scenario assumptions.

These limitations are incorporated into the interpretation of results rather than treated as reasons to abandon data-informed decision-making.

---

## 10. Repository Guide

| Notebook | Description |
|---|---|
| [Data Collection](notebooks/0_Data_Collection.ipynb) | Data preparation and source documentation |
| [EDA & Measurement Assessment](notebooks/01_EDA_Measurement_Assessment.ipynb) | Business context, data quality, and measurement assessment |
| [Bayesian MMM](notebooks/02_Baysian_MMM.ipynb) | Bayesian model development, diagnostics, and sensitivity analysis |
| [Marketing Mix Model Readout](notebooks/03_Marketing_Mix_Model_Readout.ipynb) | Executive analysis, channel response dynamics, and investment optimization |

### Project Assets

- data/ — Raw and processed simulated marketing data
- artifacts/ — Frozen Bayesian posterior and final model configurations
- outputs/ — Executive visualizations and analytical results
- notebooks/ — End-to-end analytical workflow
- [`requirements.txt`](requirements.txt) — Python dependencies

Experimental challenger posteriors are preserved locally and excluded from the public repository.

---

**Marketing Measurement & Optimization | Custom Bayesian MMM, Predictive Intelligence & Strategic Investment Decisions**