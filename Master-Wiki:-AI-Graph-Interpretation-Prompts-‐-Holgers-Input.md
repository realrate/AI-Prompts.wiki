# Causal Graph

This document provides a complete and self-contained explanation of how to read, interpret, and analyze a **RealRate causal graph**. It is intended as a reference for AI-based reporting systems.

---

## 1. Purpose of the Causal Graph

A **causal graph** is a core analytical tool developed by RealRate to interpret the **financial strength of a company** based on structured accounting data, primarily:

- Balance sheet items (assets, liabilities, equity)
- Profit and loss variables (revenues, expenses, net income)

The graph explains how these raw accounting variables are combined—via a strictly defined mathematical model—into the final target metric:

**Economic Capital Ratio (ECR)**

The key objective is **explainability**: to make the drivers of ECR transparent, traceable, and comparable across companies within the same industry.

---

## 2. Hierarchical Structure and Reading Direction

The causal graph is a **hierarchical, tree-like structure** and must be read **from top to bottom**:

- **Top layers**  
  Input variables such as revenues, operating expenses, depreciation, assets, liabilities, and similar accounting items.

- **Intermediate layers**  
  Aggregated or transformed variables that reflect economic logic (e.g. profitability components, capital measures).

- **Bottom layer**  
  The final output variable: **Economic Capital Ratio (ECR)**.

The hierarchy reflects increasing abstraction and aggregation. Moving downward corresponds to combining information; moving upward allows decomposition into underlying drivers.

---

## 3. Nodes, Edges, and Causality

### Nodes
- Each **node** represents a single variable (feature) for one specific company.
- Nodes are arranged in **layers**, grouping economically related variables.
- In AI terminology, nodes correspond to model features.

### Edges
- Edges are **directed** and represent **causal relationships**.
- Arrowheads indicate the **direction of causality**, i.e. how upstream variables contribute to downstream variables.
- The graph must always be interpreted **along the arrow direction**, from inputs toward ECR.

Graphically, a simple equation  
`Z = A + B`  
is represented as two input nodes (A, B) pointing to one output node (Z).

---

## 4. Underlying Mathematical Expert System

The causal graph is not illustrative; it is the visual representation of a **fully specified mathematical model**.

Two types of equations are embedded:

### Definition equations
- Pure accounting identities
- Examples:
  - Individual assets → total assets
  - Revenue components → total revenue

### Modeling equations
- Expert-defined economic logic
- Used to estimate company value and financial strength
- Core concepts:
  - **Economic capital from the past**: accumulated profits, proxied by equity (assets minus liabilities)
  - **Economic capital from the future**: present value of expected future profits
    - Approximated using observed net income
    - Multiplied by an empirically estimated industry-wide multiplier

All equations are consistent, additive, and benchmark-aware.

---

## 5. Benchmarking Logic and Color Encoding

In addition to causality, the graph embeds an **industry benchmark comparison**.

Each node is evaluated **relative to the industry average** of all companies in the same sector.

### Color meaning (impact on ECR):
- **Dark green**: strong positive contribution
- **Light green**: moderate positive contribution
- **Gray**: neutral or insignificant contribution
- **Light red**: moderate negative contribution
- **Dark red**: strong negative contribution

All impacts are measured **only with respect to the final variable, ECR**.

---

## 6. Node Effects

A **node effect** is the numeric value displayed on a node.

- It represents the **absolute impact on ECR**, measured in **percentage points**
- Always relative to the industry benchmark

Examples:
- **Operating expenses: +23%**  
  → Operating expenses are favorable versus the market average and increase ECR by 23 percentage points.
- **Current liabilities: −10%**  
  → Current liabilities are a weakness and reduce ECR by 10 percentage points.

Key properties:
- Absolute (percentage points, not relative percentages)
- Positive = strength, negative = weakness
- Always benchmark-relative
- Always referenced to ECR, never to intermediate nodes

---

## 7. Edge Effects

An **edge effect** quantifies how a node’s total effect is **transmitted along a specific causal path**.

- Edge effects allocate a node’s impact to downstream variables
- They make causal propagation explicit

### Conservation rule:
> **The sum of all outgoing edge effects equals the node effect.**

Implications:
- If a node has **one outgoing edge** (most common case):  
  **Node effect = edge effect**
- If a node has **multiple outgoing edges**:  
  The node effect is **split across those edges**

This guarantees mathematical consistency and traceability.

---

## 8. Path-Level Interpretation (Drill-Up Logic)

Separating node effects and edge effects enables **path-based analysis**:

- Positive and negative effects can **offset** each other
- Multiple positive effects can **reinforce**, leading to stronger downstream impacts
- Mixed effects may cancel out, resulting in gray or weakly colored nodes

### How to analyze a company:
1. Start at the **ECR node**
2. Identify dominant **green or red incoming paths**
3. Drill **upward along these paths**
4. Trace effects back to the original accounting variables

This reveals **why** ECR is strong or weak.

---

## 9. Industry Context

Benchmarking is performed across **all companies in a defined industry** (e.g. all US petrol companies).

For a single company, the causal graph:
- Highlights strengths and weaknesses versus peers
- Shows how accounting data translates into financial strength
- Compresses information that would otherwise span hundreds of pages of financial reports

---

## 10. Final Aggregation at the ECR Node

The **node effect of the Economic Capital Ratio** is obtained by:

- Summing all positive and negative contributions
- Across all causal paths
- Originating from all input variables

The final ECR effect represents the **net, benchmark-relative financial strength** of the company.

---

## 11. Summary

The RealRate causal graph combines:

- A **hierarchical causal structure**
- A **mathematically consistent expert system**
- A **quantitative industry benchmark**
- A **transparent effect attribution framework**

Together, these elements allow fast, rigorous, and explainable interpretation of company financial strength—making the ECR fully traceable back to its accounting drivers within minutes.

----

# Feature Distribution

## 1. Purpose of the Visualization
The RealRate Feature Distribution Plot visualizes the **five most important industry variables** driving the **Economic Capital Ratio (ECR)** and shows how their effects are distributed across all companies within the same industry. In an AI context, this corresponds to a **feature-importance visualization enriched with full distributional information**, rather than a simple point-based ranking.

---

## 2. Structure of the Plot
- The graphic is a **stacked visualization of five individual histograms**, one per variable.
- Each histogram represents the **distribution of that variable’s effect on ECR** across all companies in the industry.
- The plots are stacked vertically, forming a **funnel-like shape**:
  - **Top plot**: most important variable (widest distribution)
  - **Bottom plot**: least important among the five (narrowest distribution)

The funnel shape visually encodes **relative variable importance**.

---

## 3. Definition of Importance
- Importance is defined by the **spread (dispersion)** of the distribution.
- A **broader distribution** indicates that the variable creates larger deviations from the industry benchmark and therefore has a stronger impact on financial strength.
- A **narrower distribution** indicates a more limited effect and lower importance.

---

## 4. Interpretation of Individual Histograms
Each of the five plots is a histogram with the following meaning:

- **X-axis**  
  Effect on the Economic Capital Ratio, measured in **percentage points**, relative to the industry benchmark.

- **Y-axis**  
  Number of companies exhibiting a given effect size.

- **Color coding**
  - **Green bars**: positive effect on financial strength (above industry average)
  - **Red bars**: negative effect on financial strength (below industry average)

Because effects are measured **relative to the industry average ECR**, approximately:
- 50% of companies show positive effects
- 50% show negative effects

---

## 5. Distribution Shape
- Most feature distributions are **approximately normal**, with:
  - High concentration around the center
  - Few companies in the extreme left and right tails
- Deviations from normality (e.g. skewness, heavy tails, bimodality) indicate:
  - Structural asymmetries in the industry
  - Clusters of companies with unusually strong positive or negative effects

---

## 6. Smoothed Density Line
- The **blue line** overlays each histogram.
- It represents a **smoothed density estimate** of the same distribution.
- Its purpose is to highlight the underlying shape of the distribution beyond binning artifacts.

---

## 7. Industry-Level Insight
At the industry level, the plot answers:
- Which five variables matter most for ECR?
- How strongly do companies differ with respect to each variable?
- Are effects broadly distributed or concentrated?
- Are extreme positive or negative effects common or rare?

---

## 8. Company-Specific Variant
In the **company-specific feature distribution plot**:
- A **black vertical arrow** is added to each relevant histogram.
- The arrow marks the **exact position of the selected company** within the industry-wide distribution.
- This allows direct assessment of:
  - Whether the company performs above or below average
  - How extreme its position is relative to peers

---

## 9. Conceptual Classification
The RealRate Feature Distribution Plot is a **modern AI explainability visualization** that combines:
- Feature importance ranking
- Full cross-sectional distributions
- Benchmark-relative interpretation

It goes beyond classical bar-based importance charts by preserving **heterogeneity, asymmetry, and tail risk** across companies.

----

# Regression Plot 

## Purpose of the Regression Plot

The RealRate regression plot compares **forecasted company valuations** generated by the RealRate model with **observed stock market valuations**. A positive relationship indicates that the model effectively explains observed market prices.

---

## Axes Definition

### X-axis: Modeled Economic Capital Ratio (ECR)

The Economic Capital Ratio (ECR) represents the RealRate model valuation of a company and is defined as:

\[
\mathrm{ECR} = \frac{\text{Modelled Company Valuation}}{\text{Total Assets}}
\]

---

### Y-axis: Observed Stock Market Value Ratio

The observed stock market value ratio represents the market-based valuation and is defined as:

\[
\text{Observed Market Value Ratio}
= \frac{\text{Outstanding Shares} \times \text{Share Price}}{\text{Total Assets}}
\]

Both quantities are normalized by total assets to ensure **cross-company comparability**.

---

## Data Structure

- Each regression plot covers **one industry** and **one accounting year**.
- Each point in the scatter plot represents **one company** within that industry-year.
- The plot is a **cross-sectional statistical scatterplot**, not a time series.
- Under a well-performing model, the resulting point cloud is expected to be **oval-shaped and upward sloping**.

---

## Reference and Regression Lines

### Identity Line (Orange, 45° Line)

- The orange line represents the **theoretical identity line**:

\[
y = x
\]

- If all company observations lay on this line, the RealRate model would **perfectly replicate observed market valuations**.

---

### Regression Line (Blue Line)

- The blue line represents the **empirically estimated regression** between modeled ECR and observed market value ratios.
- An **upward-sloping** regression line indicates a positive relationship between the RealRate model and observed market prices.
- A **downward-sloping** regression line would imply that the model acts as an **anti-indicator**.

---

## Correlation Measure

- The strength and direction of the relationship are summarized by the **rank correlation coefficient** shown in the plot.
- Rank correlation measures the statistical correlation between:
  - The ranks of companies sorted by modeled ECR, and
  - The ranks of companies sorted by observed stock market value ratios.
- Rank correlation is **robust to outliers**, as it:
  - Assigns equal weight to each company,
  - Ignores absolute magnitudes, and
  - Considers only the relative ordering of firms.

---

## Uncertainty and Confidence Area

- The regression line is surrounded by a **grey-blue shaded confidence band**.
- This band represents **regression uncertainty** and statistical significance.
- The width of the confidence band varies across the x-axis:
  - It is **narrower** where many companies are observed,
  - It becomes **broader** where fewer observations are available.

---

## Point Encoding

- Each company is represented by a **single node** in the scatter plot.
- The **node size** reflects company size (e.g., larger firms appear as larger nodes).

---

## Interpretation and Use Cases

### Model Performance Assessment

- The regression plot summarizes **how well the RealRate model explains observed market valuations** at the industry level.
- Strong alignment between the point cloud, the regression line, and the identity line indicates high explanatory power and good calibration.

---

### Investment Signals (Model-Based Perspective)

- **Companies above the blue regression line**  
  - Observed market valuation exceeds the model-implied valuation.
  - If the RealRate model is assumed to be correct, this can be interpreted as a **potential sell signal**, as market prices may revert toward model values.

- **Companies below the blue regression line**  
  - Observed market valuation is below the model-implied valuation.
  - If the RealRate model is assumed to be correct, this can be interpreted as a **potential buy signal**, as market prices may adjust upward toward model values.

---

### Alternative Perspective (Market-Based)

- If market prices are assumed to be more informative than model valuations:
  - Persistent deviations may indicate areas where **model valuations could converge toward market levels** over time.

---

## Summary

The RealRate regression plot provides a concise, statistically grounded visualization of:

- The explanatory power of the RealRate model,
- Industry-wide valuation consistency,
- Relative over- and undervaluation signals, and
- A robust, outlier-resistant correlation structure.

It supports both **analytical validation** and **investment-oriented interpretation** at the industry level.

----

# Feature Importance

The **RealRate Feature Importance Graph** highlights the most influential industry features (economic variables) driving financial health outcomes. The final target variable is the **Economic Capital Ratio (ECR)**, shown at the bottom of the graph.

### Structure and Semantics
- The graph **shares the same structure as the causal graph**:
  - **Nodes** represent economic variables derived from the balance sheet and profit & loss statement.
  - **Edges** represent modeled economic relationships and point in the **direction of causality**.
- The **tree structure** encodes the **model equations** of the RealRate economic model.
- **Leaf nodes** correspond to base economic inputs; higher nodes represent derived relationships.

### Importance Encoding
- **Node color** indicates importance:
  - Dark colors: highest importance
  - Lighter colors: moderate importance
  - Gray: low or negligible importance
- **Node labels** display normalized importance values:
  - The most important node is set to **100 percentage points**.
  - All other nodes are scaled relative to the maximum effect.
  - Importance therefore ranges from **0 to 100** and is directly comparable.
- **Edge width** additionally encodes importance:
  - Thicker edges indicate stronger contribution to the final variable.

### Interpretation and Use
- The graph enables **rapid identification of key causal drivers** of ECR at a glance.
- **Complete importance paths** are visible:
  - Sequences of dark nodes connected by prominent edges trace major drivers back to their origin.
- The visualization combines **causality, magnitude of effect, and model structure** in a single view.

### Summary
The RealRate Feature Importance Graph is a tree-based, causal visualization that explains **which variables matter most and why**. By integrating normalized importance, directional causality, and economic model structure, it provides a clear, interpretable explanation of the drivers behind ECR—making the model’s behavior transparent and explainable.

----

# Strength & Weakness Over Time

The **Strengths and Weaknesses plot** illustrates how a company’s most significant **positive** and **negative** drivers of financial strength evolve over time. This is a **company-specific** visualization derived from the RealRate model.

## What the Plot Shows

- The plot displays **exactly two model variables**:
  - **Greatest Strength** (upper line, green)
  - **Greatest Weakness** (lower line, red)
- These variables are the features with the **largest positive and negative impact** on the company’s financial strength, measured by the **Economic Capital Ratio (ECR)**.

## Axes and Measures

- **Y-axis (Effect / Impact):**  
  - Measured in **percentage points**.
  - Represents the **change in ECR** induced by a specific variable.
  - Positive values indicate an increase in financial strength; negative values indicate a decrease.

- **X-axis (Time):**  
  - One observation per year.
  - Includes all years for which the RealRate model and ranking have been computed for the company.

## Interpretation of Lines

- **Upper Green Line (Strength):**
  - Represents the company’s strongest positive driver.
  - Typically located in the **positive domain**.
  - Higher values indicate a stronger positive contribution to ECR.

- **Lower Red Line (Weakness):**
  - Represents the company’s strongest negative driver.
  - Typically located in the **negative domain**.
  - Lower values indicate a stronger negative impact on ECR.

## Trend Analysis

- **Upward-sloping line:**  
  - The corresponding strength or weakness is **intensifying** over time.
- **Line moving toward zero:**  
  - The impact of that strength or weakness is **diminishing**.
- **Stable line:**  
  - Indicates a persistent, unchanged structural driver.

## Key Insight

The Strengths and Weaknesses plot enables rapid identification of:
- The **single most important strength** and **single most important weakness** of a company.
- How these drivers **develop over time**, revealing whether the company’s financial profile is improving or deteriorating with respect to its dominant structural factors.

This makes the plot particularly useful for **trend analysis**, **management assessment**, and **strategic comparison across time**.

----

# Balance Sheet

The **RealRate balance sheet plot** provides a high-level, time-series summary of a company’s balance sheet structure and its evolution over time.

## What the Plot Shows

- **Assets** are displayed as a **blue line** over time.
- **Liabilities** are displayed as a **red line** over time.
- **Equity** is not shown as a separate line; instead, it is represented by the **shaded area between assets and liabilities**.

This visualization is based on the fundamental balance sheet identity:

> **Equity = Assets − Liabilities**

## Interpretation Logic

- Under normal financial conditions, **assets exceed liabilities**, meaning the blue line lies above the red line.
- The **distance between the two lines** represents the company’s equity.
- If liabilities approach assets, the shaded equity area narrows, indicating weakening financial buffers.
- In extreme cases where **liabilities exceed assets**, equity becomes **negative**, signaling financial distress.

## Economic Meaning

- Equity reflects the **accumulation of past profits** and retained earnings.
- It is a key contributor to the company’s **market value** and long-term financial stability.
- Persistent growth in assets relative to liabilities indicates strengthening fundamentals.

## Axes Definition

- **X-axis:** Observed years (time).
- **Y-axis:** Assets and liabilities, measured in **US dollars**.

## Summary

The RealRate balance sheet plot allows a compact assessment of how a company’s **assets, liabilities, and equity evolve over time**. By visualizing both absolute levels and trends, it supports evaluation of financial resilience, balance sheet quality, and long-term development dynamics.

----

# P&L (Income Statement)

## Overview
The **RealRate Profit and Loss Plot** visualizes the development of a company’s revenues and expenses over time. It provides a high-level summary of the company’s profit and loss (income) statement and highlights whether the business generates profits or incurs losses across accounting years.

## Axes
- **X-axis:** Observed accounting years  
- **Y-axis:** Revenues and expenses, measured in US dollars

## Lines and Areas
- **Blue line:** Revenues over time  
- **Red line:** Expenses over time  
- **Shaded area between lines:**  
  - **Green area:** Profit (revenues exceed expenses)  
  - **Red area:** Loss (expenses exceed revenues)

## Interpretation
- The vertical distance between the revenue and expense lines represents the **annual profit or loss**.
- When the blue line is consistently above the red line, the company operates profitably.
- When the red line exceeds the blue line, the company incurs losses.
- An expanding green shaded area indicates **increasing profitability**.
- A shrinking green area or growing red area signals **deteriorating earnings performance**.

## Analytical Insight
- The plot helps assess whether revenues and expenses evolve favorably over time.
- Positive divergence between revenues and expenses implies improving operational performance.
- Sudden changes or gaps between the lines may indicate structural shifts, cost pressure, or revenue volatility.

## Summary
The profit and loss plot offers a concise, visual assessment of a company’s earnings dynamics, enabling quick evaluation of profitability trends and the sustainability of revenue relative to expenses.

----

# Index

The **RealRate Index** visualizes how financial strength evolves over time at both the **company** and **industry** level. Financial strength is measured by the **Economic Capital Ratio (ECR)**, which is computed consistently for all companies within a given industry and for all available historical accounting years.

## Key Elements of the Graphic

- **Company-Specific ECR (Blue Line)**  
  The blue line represents the evolution of the **Economic Capital Ratio of an individual company** over time. It shows how the financial health of that specific company strengthens or weakens across accounting years.

- **Industry Distribution (Box-and-Whisker Plots)**  
  For each year, the distribution of ECRs across **all companies in the industry** is shown using a box-and-whisker plot:
  - **Whiskers**  
    - Lower whisker: **10th percentile** (colored red)  
    - Upper whisker: **90th percentile** (colored green)  
    These represent the lower and upper extremes of industry financial strength.
  - **Interquartile Range (Blue Box)**  
    The vertical blue bar covers the **25th to 75th percentile**, representing the central range where the middle 50% of companies are located.
  - **Industry Median (Black Line)**  
    The black horizontal line inside the box represents the **50th percentile (median)**. Half of the companies have a higher ECR, and half have a lower ECR.

- **Industry Index (Black Line Over Time)**  
  The black median line, when viewed across years, forms the **industry index**.  
  - An upward trend indicates improving overall financial strength of the industry.  
  - A downward trend indicates weakening industry-wide financial health.

## How to Read the Chart

- Compare the **company’s blue ECR line** with the **black industry median line** to assess whether the company is positioned **above or below the market median**.
- Observe changes over time to understand:
  - Whether the company is converging toward or diverging from the industry.
  - Whether the overall industry is becoming financially stronger or weaker.

## Axes

- **X-axis:** Accounting years  
- **Y-axis:** Economic Capital Ratio (ECR)

## Summary

The RealRate Index provides a **high-level, longitudinal view** of financial strength:
- At the **company level**, via the individual ECR trajectory.
- At the **industry level**, via the evolving distribution and median index.

By combining company-specific dynamics with industry-wide context, the index enables a clear assessment of relative positioning and structural trends in financial health over time.
