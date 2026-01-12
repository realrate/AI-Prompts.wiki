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


Both measures are normalized by total assets to ensure **cross-company comparability**.

---

## Data Structure

- Each plot covers **one industry** and **one accounting year**.
- Each point in the scatter plot represents **one company** within that industry-year.
- The plot is a **cross-sectional statistical scatterplot**, not a time series.
- The point cloud is expected to be **oval-shaped and upward sloping** under a well-performing model.

---

## Reference and Regression Lines

### Identity Line (Orange, 45° Line)

- Represents a **perfect fit** between model valuation and observed market valuation.
- If all points lay on this line, the RealRate model would **exactly replicate market prices**.

### Regression Line (Blue Line)

- Shows the **empirically observed relationship** between modeled ECR and market values.
- An **upward slope** indicates a positive relationship between the model and reality.
- A **downward slope** would imply that the model acts as an **anti-indicator**.

---

## Correlation Measure

- The slope and strength of the relationship are summarized by the **rank correlation coefficient** shown in the plot.
- Rank correlation measures the correlation between:
- The ranks of companies sorted by modeled ECR
- The ranks of companies sorted by observed market value ratios
- This measure is **robust to outliers**, as it:
- Assigns equal weight to each company
- Ignores absolute value magnitudes
- Focuses solely on relative ordering

---

## Uncertainty and Confidence Area

- The blue regression line is surrounded by a **grey-blue shaded confidence band**.
- This area represents **regression uncertainty** and statistical significance.
- The width of the band varies:
- **Narrower** where many companies are observed
- **Wider** where fewer companies are available

---

## Point Encoding

- Each company is represented by a **single node**.
- **Node size** reflects company size (e.g., larger firms appear as larger nodes).

---

## Interpretation and Use Cases

### Model Performance

- The plot visually summarizes **how well the RealRate model explains market valuations** for a given industry and year.
- Strong alignment between points, regression line, and identity line indicates good explanatory power.

### Investment Signals (Model-Driven Perspective)

- **Companies above the blue regression line**  
- Market valuation exceeds model valuation  
- If you trust the RealRate model: **potential sell signal**
- Expect market prices to revert downward toward model value

- **Companies below the blue regression line**  
- Market valuation is below model valuation  
- If you trust the RealRate model: **potential buy signal**
- Expect market prices to adjust upward toward model value

### Alternative Perspective (Market-Driven)

- If you trust market prices more than the model:
- Deviations may indicate areas where **model valuations could converge toward market levels** in the future

---

## Summary

The RealRate regression plot provides a compact, statistically grounded view of:

- Model explanatory power
- Industry-wide valuation consistency
- Relative over- and undervaluation signals
- Robust, outlier-resistant correlation structure

It serves both **analytical** and **investment-oriented** use cases at the industry level.

----

# Feature Importance

----

# Strength & Weakness Over Time

----

# Balance Sheet

----

# P&L (Income Statement)

----

# Index

