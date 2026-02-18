## Causal Graph

### AI Prompt:

---

**Purpose of the Causal Graph**
The RealRate causal graph is a core analytical instrument for explaining a company’s financial strength based on structured accounting data. It integrates balance sheet items (assets, liabilities, equity) and profit-and-loss variables (revenues, expenses, net income) into a single target metric: the Economic Capital Ratio (ECR). The primary objective is explainability—making the drivers of ECR transparent, traceable, and comparable across companies within the same industry.

**Hierarchical Structure and Reading Direction**
The graph follows a hierarchical, tree-like structure that must be read from top to bottom. Input variables appear in the upper layers, intermediate layers contain aggregated or transformed economic concepts, and the bottom layer shows the final output, ECR. Moving downward represents increasing abstraction and aggregation; moving upward enables decomposition into underlying accounting drivers.

**Nodes, Edges, and Causality**
Each node represents a single variable (feature) for a specific company and is positioned within economically related layers. Directed edges encode causal relationships, with arrowheads indicating how upstream variables contribute to downstream variables. Interpretation must always follow the arrow direction, from inputs toward ECR. Simple equations are represented graphically by multiple input nodes pointing to a single output node.

**Underlying Mathematical Expert System**
The causal graph is the visual representation of a fully specified mathematical model, not an illustrative diagram. It embeds two equation types: (1) definition equations that reflect accounting identities (e.g., asset components summing to total assets), and (2) modeling equations that encode expert-defined economic logic for estimating financial strength. Core concepts include economic capital from the past (accumulated profits proxied by equity) and from the future (expected profits approximated via net income and scaled by an empirically estimated, industry-wide multiplier). All equations are additive, consistent, and benchmark-aware.

**Benchmarking Logic and Color Encoding**
Each node is evaluated relative to the industry average for the same sector. Color encodes the direction and magnitude of impact on ECR: dark green (strong positive), light green (moderate positive), gray (neutral), light red (moderate negative), and dark red (strong negative). All colors and effects are referenced exclusively to ECR.

**Node Effects**
A node effect is the numeric value displayed on a node and represents the absolute impact on ECR in percentage points, relative to the industry benchmark. Positive values indicate strengths; negative values indicate weaknesses. Node effects are absolute (percentage points, not relative percentages), benchmark-relative, and always referenced to ECR rather than to intermediate variables.

**Edge Effects**
Edge effects quantify how a node’s total effect is transmitted along specific causal paths. They allocate the node effect to downstream variables and make causal propagation explicit. A conservation rule applies: the sum of all outgoing edge effects equals the node effect. If a node has a single outgoing edge, the node and edge effects are identical; if multiple edges exist, the effect is split accordingly, ensuring mathematical consistency and traceability.

**Path-Level Interpretation (Drill-Up Logic)**
Separating node and edge effects enables path-based analysis. Positive and negative effects can offset or reinforce each other as they propagate. To analyze a company, start at the ECR node, identify dominant positive or negative incoming paths, and drill upward along those paths to the original accounting variables. This reveals the concrete drivers behind a strong or weak ECR outcome.

**Industry Context**
Benchmarking is performed across all companies within a defined industry. For an individual company, the causal graph highlights strengths and weaknesses versus peers, translates raw accounting data into financial strength, and compresses insights that would otherwise require extensive financial reporting.

**Final Aggregation at the ECR Node**
The ECR node effect is obtained by summing all positive and negative contributions across every causal path originating from all input variables. The resulting value represents the company’s net, benchmark-relative financial strength.

---

## Feature Distribution 

### AI Prompt

---

**Purpose of the Visualization**
The RealRate Feature Distribution Plot illustrates the five most influential industry variables driving the Economic Capital Ratio (ECR) and shows how their effects are distributed across all companies within the same industry. In AI terms, it is a feature-importance visualization enriched with full cross-sectional distributions rather than a simple point-based ranking, enabling a more nuanced assessment of impact and variability.

**Structure of the Plot**
The visualization consists of five vertically stacked histograms, one per variable. Each histogram displays the distribution of that variable’s effect on ECR across the industry. The plots are ordered from top to bottom by importance, creating a funnel-like shape: the most important variable appears at the top with the widest distribution, and the least important of the five appears at the bottom with the narrowest distribution. The funnel shape directly encodes relative importance.

**Definition of Importance**
Variable importance is defined by dispersion. A broader distribution indicates that the variable generates larger deviations from the industry benchmark and therefore exerts a stronger influence on financial strength. Conversely, a narrower distribution reflects a more limited effect and lower importance.

**Interpretation of Individual Histograms**
Each histogram shows the effect on ECR (x-axis), measured in absolute percentage points relative to the industry benchmark, against the number of companies exhibiting that effect size (y-axis). Color coding indicates direction: green bars represent positive effects on financial strength, while red bars represent negative effects. Because all effects are benchmark-relative, approximately half of the companies exhibit positive effects and half negative effects for each variable.

**Distribution Shape and Economic Meaning**
Most feature distributions are approximately normal, with a high concentration near the center and relatively few companies in the extreme tails. Deviations from normality—such as skewness, heavy tails, or bimodality—signal structural asymmetries within the industry or the presence of clusters of companies with unusually strong positive or negative effects.

**Smoothed Density Line**
A blue smoothed density line overlays each histogram. This line represents a continuous density estimate of the same data and is used to highlight the underlying shape of the distribution independent of histogram binning artifacts.

**Industry-Level Insights**
At the industry level, the plot answers which five variables matter most for ECR, how strongly companies differ with respect to each variable, whether effects are broadly dispersed or concentrated, and how common or rare extreme positive or negative effects are.

**Company-Specific Variant**
In the company-specific version of the feature distribution plot, a black vertical arrow is added to each relevant histogram. The arrow marks the selected company’s exact position within the industry-wide distribution, allowing direct assessment of whether the company performs above or below average and how extreme its position is relative to peers.

**Conceptual Classification**
The RealRate Feature Distribution Plot is a modern AI explainability visualization that combines feature-importance ranking, full cross-sectional distributions, and benchmark-relative interpretation. It extends classical bar-based importance charts by preserving heterogeneity, asymmetry, and tail risk across companies.

---

## Regression Plot 

### AI Prompt

---

**Purpose of the Regression Plot**
The RealRate regression plot evaluates how well the RealRate model explains observed stock market valuations. It compares model-implied company valuations, expressed via the Economic Capital Ratio (ECR), with actual market-based valuations. A positive and well-aligned relationship indicates that the model captures the cross-sectional structure of market prices within an industry.

**Axes Definition and Normalization Logic**
The x-axis shows the modeled Economic Capital Ratio (ECR), defined as the ratio of the RealRate model valuation of a company to its total assets. The y-axis shows the observed stock market value ratio, defined as market capitalization (outstanding shares multiplied by share price) divided by total assets. Normalizing both quantities by total assets ensures comparability across companies of different sizes and capital structures.

**Data Structure and Statistical Nature**
Each regression plot represents a single industry and a single accounting year. Every point in the scatter plot corresponds to one company within that industry-year. The visualization is purely cross-sectional and does not represent a time series. Under a well-performing model, the point cloud is expected to be upward sloping and approximately oval-shaped, reflecting a coherent positive relationship.

**Reference and Regression Lines**
The orange 45-degree identity line represents the theoretical benchmark where modeled valuations exactly match observed market valuations. Perfect alignment of all points with this line would imply a flawless model. The blue regression line represents the empirically estimated relationship between modeled ECR and observed market value ratios. An upward slope indicates that higher model valuations are associated with higher market valuations, while a downward slope would imply that the model acts as an anti-indicator.

**Correlation Measure and Robustness**
The strength and direction of the relationship are summarized by a rank correlation coefficient displayed in the plot. Rank correlation measures the association between the ordering of companies by modeled ECR and by observed market valuation. It is robust to outliers because it assigns equal weight to each firm, ignores absolute magnitudes, and focuses solely on relative rankings.

**Uncertainty and Confidence Band**
The regression line is surrounded by a grey-blue shaded confidence band representing statistical uncertainty. The band narrows in regions with many observations and widens where fewer companies are present. This visualizes the varying precision of the regression estimate across the range of modeled valuations.

**Point Encoding and Company Size**
Each company is represented by a single node in the scatter plot. Node size reflects company size, so larger firms appear as larger points. This allows simultaneous assessment of valuation alignment and the economic relevance of individual observations.

**Interpretation for Model Performance**
At the industry level, the regression plot provides a compact assessment of model quality. Strong alignment between the point cloud, the regression line, and the identity line indicates high explanatory power and good calibration of the RealRate model relative to market prices.

**Investment-Oriented Interpretation (Model-Centric View)**
Companies located above the blue regression line have observed market valuations exceeding the model-implied valuation. If the model is assumed to be correct, these cases can be interpreted as potential overvaluation and thus possible sell signals. Companies below the regression line have lower observed market valuations than implied by the model and may be interpreted as potential undervaluation or buy signals.

**Alternative Market-Centric Perspective**
If market prices are assumed to be more informative than model valuations, persistent deviations from the identity or regression line may indicate areas where the model could converge toward market valuations over time. In this view, the plot highlights model limitations rather than mispricing.

--- 

## Feature Importance 

### **AI Prompt**

---

**Purpose of the Feature Importance Graph**
The RealRate Feature Importance Graph highlights the most influential industry features (economic variables) driving financial health outcomes. The final target variable is the Economic Capital Ratio (ECR), which appears at the bottom of the graph and serves as the aggregation point for all upstream effects.

**Structure and Semantics**
The graph follows the same structural logic as the causal graph. Nodes represent economic variables derived from the balance sheet and profit and loss statement, while edges represent modeled economic relationships and point in the direction of causality. The overall tree structure encodes the model equations of the RealRate economic model. Leaf nodes correspond to base economic inputs, and higher-level nodes represent derived or aggregated economic relationships.

**Importance Encoding**
Importance is encoded directly within the graph. Node color reflects importance, with dark colors indicating the highest importance, lighter colors indicating moderate importance, and gray indicating low or negligible importance. Node labels display normalized importance values: the most important node is set to 100 percentage points, and all other nodes are scaled relative to this maximum. Importance therefore ranges from 0 to 100 and is directly comparable across all variables. Edge width provides an additional encoding, where thicker edges indicate a stronger contribution to the final variable.

**Interpretation and Use**
The graph enables rapid identification of the key causal drivers of ECR at a glance. Complete importance paths are visible, as sequences of dark nodes connected by prominent edges trace the major drivers back to their original economic inputs. The visualization combines causality, magnitude of effect, and model structure in a single, compact view, supporting efficient analytical interpretation.

---

## Strength & Weakness Over Time

### AI Prompt

---

**Purpose of the Visualization**
The Strengths and Weaknesses plot shows how a company’s most significant positive and negative drivers of financial strength evolve over time. It is a company-specific visualization derived from the RealRate model and focuses exclusively on the dominant structural factors influencing financial health.

**What the Plot Shows**
The plot displays exactly two model variables: the greatest strength, shown as the upper green line, and the greatest weakness, shown as the lower red line. These variables are the features with the largest positive and negative impact on the company’s financial strength, as measured by the Economic Capital Ratio (ECR).

**Axes and Measures**
The y-axis represents the effect or impact, measured in absolute percentage points. It captures the change in ECR induced by a specific variable, where positive values indicate an increase in financial strength and negative values indicate a decrease. The x-axis represents time, with one observation per year, covering all years for which the RealRate model and ranking have been computed for the company.

**Interpretation of the Lines**
The upper green line represents the company’s strongest positive driver and is typically located in the positive domain; higher values correspond to a stronger positive contribution to ECR. The lower red line represents the company’s strongest negative driver and is typically located in the negative domain; lower values indicate a stronger negative impact on ECR.

**Trend Analysis**
An upward-sloping line indicates that the corresponding strength or weakness is intensifying over time. A line moving toward zero indicates that the impact of that strength or weakness is diminishing. A stable, flat line indicates a persistent and largely unchanged structural driver.

**Key Insight and Use Cases**
The Strengths and Weaknesses plot enables rapid identification of the single most important strength and the single most important weakness of a company, and shows how these drivers develop over time. This reveals whether the company’s financial profile is improving or deteriorating with respect to its dominant structural factors, making the plot particularly useful for trend analysis, management assessment, and strategic comparison across time.

---

## Balance Sheet

### AI Prompt

---

**Purpose of the Visualization**
The RealRate balance sheet plot provides a high-level, time-series view of a company’s balance sheet structure and its evolution over time. It condenses core balance sheet dynamics into a single visual that highlights financial stability and structural trends.

**What the Plot Shows**
Assets are displayed as a blue line over time, while liabilities are displayed as a red line. Equity is not shown as a separate line; instead, it is represented by the shaded area between assets and liabilities. This representation directly follows the fundamental balance sheet identity: equity equals assets minus liabilities.

**Interpretation Logic**
Under normal financial conditions, assets exceed liabilities, so the blue line lies above the red line. The vertical distance between the two lines corresponds to the company’s equity. As liabilities move closer to assets, the shaded equity area narrows, indicating weakening financial buffers. In extreme cases where liabilities exceed assets, equity becomes negative, signaling financial distress.

**Economic Meaning**
Equity reflects the accumulation of past profits and retained earnings and is a key contributor to a company’s market value and long-term financial stability. Persistent growth in assets relative to liabilities indicates strengthening fundamentals, while erosion of this gap points to declining balance sheet resilience.

**Axes Definition**
The x-axis shows the observed years, representing time. The y-axis shows assets and liabilities measured in US dollars.

---

## P&L (Income Statement)

### AI Prompt

You are give a company-specific P&L statement graph, I want you to explain it and provide further interesting information. 

**Overview**
The RealRate Profit and Loss plot visualizes the development of a company’s revenues and expenses over time. It provides a high-level summary of the profit and loss (income) statement and indicates whether the business generates profits or incurs losses across accounting years.

**Axes Definition**
The x-axis shows the observed accounting years. The y-axis displays revenues and expenses measured in US dollars.

**Lines and Shaded Areas**
Revenues are shown as a blue line over time, while expenses are shown as a red line. The shaded area between the two lines represents the profit or loss outcome: a green area indicates profit, where revenues exceed expenses, and a red area indicates loss, where expenses exceed revenues.

**Interpretation Logic**
The vertical distance between the revenue and expense lines corresponds to the annual profit or loss. When the blue line remains consistently above the red line, the company operates profitably. When the red line exceeds the blue line, the company incurs losses. An expanding green shaded area signals increasing profitability, whereas a shrinking green area or a growing red area indicates deteriorating earnings performance.

**Analytical Insight**
The plot supports assessment of whether revenues and expenses evolve favorably over time. A positive divergence between revenues and expenses implies improving operational performance. Sudden changes or widening gaps between the lines may indicate structural shifts, rising cost pressure, or revenue volatility.

---

## Index

### AI Prompt

You are give a company-specific index graph, I want you to explain it and provide further interesting information. 

**Purpose of the Visualization**
The RealRate Index shows how financial strength evolves over time at both the company and industry level. Financial strength is measured by the Economic Capital Ratio (ECR), which is computed consistently for all companies within a given industry and for all available historical accounting years.

**Company-Specific ECR**
The blue line represents the evolution of the Economic Capital Ratio of an individual company over time. It shows how the financial health of that specific company strengthens or weakens across accounting years.

**Industry Distribution (Box-and-Whisker Plots)**
For each year, the distribution of ECRs across all companies in the industry is displayed using a box-and-whisker plot. The lower whisker represents the 10th percentile and is colored red, while the upper whisker represents the 90th percentile and is colored green. These whiskers capture the lower and upper extremes of industry financial strength.

**Interquartile Range and Median**
The vertical blue box spans from the 25th to the 75th percentile, representing the central range where the middle 50% of companies are located. The black horizontal line inside the box marks the 50th percentile, or median, meaning that half of the companies have a higher ECR and half have a lower ECR.

**Industry Index Over Time**
When the black median line is viewed across years, it forms the industry index. An upward trend indicates improving overall financial strength of the industry, while a downward trend indicates weakening industry-wide financial health.

**How to Read the Chart**
By comparing the company’s blue ECR line with the black industry median line, it is possible to assess whether the company is positioned above or below the market median. Observing changes over time reveals whether the company is converging toward or diverging from the industry and whether the overall industry is becoming financially stronger or weaker.

**Axes Definition**
The x-axis shows accounting years, and the y-axis shows the Economic Capital Ratio (ECR).

---

## Decision Tree

### AI Prompt 

**Purpose of the Tree**  
Briefly explain that the decision tree identifies which financial characteristics most strongly separate companies into higher or lower ECR groups, using a small number of sequential financial conditions. Clarify that the tree reveals structural drivers of capital efficiency at the industry level.

**Primary Industry Driver**    
Explain the top split of the tree as the single most important discriminator of ECR at the industry level. Describe what this variable represents economically and why it structurally matters for capital efficiency. Describe how it separates the industry into distinct ECR regimes.

**Main ECR Regimes**    
Compare the main branches of the tree as distinct financial regimes:

* Describe structurally stronger vs weaker ECR profiles.
* Clarify whether ECR differences are primarily driven by:
    *  Balance-sheet structure
    *  Operating performance
* Explain how structural positioning influences achievable ECR levels.
       
**Key Differentiators**    
Name the most important variables appearing high in the tree.
Explain how they interact to amplify or constrain ECR outcomes.

**High- and Low-ECR Company Profiles**      
Describe, in business terms, the typical characteristics of:
*   High-ECR companies
*   Low-ECR companies

**Manager’s Takeaway (Mandatory)**    
One paragraph summarizing:
What fundamentally separates strong and weak ECR companies in this industry
Which drivers are structurally embedded versus managerially influenceable
What the tree implies for benchmarking and strategic positioning

**Absolute Size Effect (Mandatory Note)**    

Explicitly include:
The decision tree uses absolute balance sheet and P&L numbers, not normalized ratios.

Explain that this allows identification of scale-driven and capital-intensity effects that are not visible in the causal graph, which is based on normalized input variables. Clarify whether absolute size itself appears to influence ECR.
