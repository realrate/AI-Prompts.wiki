# Casual Graph

This causal graph explains the financial strength of a single company as measured by its Economic Capital Ratio (ECR), relative to the industry benchmark. Each node represents a key financial driver and quantifies its effect on ECR, expressed in percentage points, resulting from that variable being better or worse than the market average. The values shown in the nodes do not describe absolute financial magnitudes but isolate the directional contribution of each factor to the company’s overall ECR deviation from the benchmark.

Directed edges indicate causal dependencies between variables, forming coherent causal chains. Green paths represent reinforcing mechanisms where above-benchmark performance in upstream variables propagates positively through the system and strengthens ECR. Conversely, red paths highlight adverse causal chains where below-benchmark positioning in specific variables transmits negative effects and weakens financial strength. These paths allow attribution of ECR performance to underlying structural drivers rather than isolated metrics.

The final node, Economic Capital Ratio, aggregates all upstream effects and shows by how many percentage points the company’s ECR lies above or below the market average. As such, the graph provides a decomposed, causally consistent explanation of why the company exhibits stronger or weaker financial resilience compared with its peers, identifying both dominant positive contributors and critical structural weaknesses.

----

# Feature Distribution

This graph explains how a single variable (feature) is distributed across a population of observations, in this case all companies within the given industry. Its purpose is to show the distribution of all the effects. It showes where a specific company's effect sits relative to the overall distribution.

The horizontal axis represents the value range of the feature's effects. Moving from left to right means the feature value increases. The vertical axis represents frequency or density, indicating how many observations fall into each value range. It is a histogram. Taller areas or bars mean that many observations share similar values in that region.

The main shape of the graph shows the empirical distribution of the feature. Wide, tall regions indicate typical or common values, while thin tails indicate extreme or unusual values. The overall shape helps identify skewness, concentration, dispersion, and the presence of outliers.

If the graph includes a highlighted marker or vertical line, it represents a specific company, entity, or observation. This marker should be interpreted comparatively: it shows where the entity lies relative to peers, not whether the value is intrinsically good or bad. A position near the center indicates a typical value, while a position in the tails indicates an unusually low or high value.

Colors are used to separate roles rather than meaning. Neutral colors typically represent the population distribution, while a contrasting color highlights the specific observation. Color intensity does not imply importance or quality; it is purely a visual aid for comparison.

Area, height, or smoothness reflect data density, not probability guarantees. Peaks indicate regions with many observations; flat or sparse regions indicate low representation. The graph does not imply causality, trends over time, or performance outcomes.

Overall, the purpose of this graph is diagnostic and comparative. It helps answer questions such as: Is this value typical or extreme?, How dispersed is this feature across companies?, and Does this observation sit in a crowded or rare part of the distribution? It is a foundational tool for interpretation, normalization, and downstream analysis, and provides essential context for understanding how individual feature values should be interpreted within a broader population.

----

# Regression Plot

This regression plot shows the statistical relationship between a selected driver and a target metric within the RealRate framework.The x-axis displays the explanatory variable, and the y-axis displays the target metric. In industry regressions, each point represents one company, capturing cross-sectional variation across the peer group. In company-specific regressions, each point represents one observation for the same firm (e.g. reporting periods or internal scenarios), capturing within-company variation.

The regression line represents the average statistical relationship. At industry level, it reflects the typical peer-group relationship used as a benchmark. At company level, it reflects the firm’s internal relationship relative to its own history. An upward slope indicates a positive association; a downward slope indicates a negative association. In line with RealRate methodology, the slope indicates direction and relative strength, not causality.

Confidence or prediction bands, if shown, indicate estimation uncertainty. Narrow bands suggest a stable relationship (across peers or within the firm), while wide bands indicate heterogeneity or limited explanatory power.

The dispersion of observations around the regression line is central for interpretation. Tight clustering signals a structurally relevant driver. Wide dispersion indicates that additional company-specific effects dominate beyond the variable shown. In company plots, outliers highlight periods where internal dynamics deviate from the average pattern.

Colors and visual elements follow RealRate design standards and serve clarity only. They do not encode performance, risk, or rating outcomes unless explicitly stated.

Overall, the regression plot is an explanatory benchmark tool. At industry level, it assesses structural relevance and heterogeneity across peers. At company level, it evaluates whether a driver is materially linked to the firm’s outcomes. The plot does not imply causality and should be interpreted as one input within the broader RealRate analytical and causal framework.

----

# Feature Importance

This graph explains which input factors matter most in a model and how strongly they influence the model’s output. Its purpose is not to show raw data or financial results, but to make the model’s decision logic transparent by ranking features according to their importance.

Each bar represents one feature used by the model. The length of the bar indicates how influential that feature is relative to the others. Longer bars mean the model relies more heavily on that feature when producing its output, while shorter bars indicate a smaller role. Importance is always relative within the model and should not be interpreted as an absolute measure.

The ordering of the bars, typically from top to bottom, reflects descending importance. This makes it easy to identify the key drivers at a glance and to distinguish primary signals from secondary or marginal ones. A feature appearing near the top is structurally important for the model’s behavior, even if its real-world interpretation still requires domain context.

Colors are used for readability and grouping, not for evaluation. They do not indicate whether a feature is good or bad, positive or negative. Direction of impact (increasing or decreasing the target) is not shown unless explicitly encoded elsewhere; this graph focuses purely on magnitude of influence.

Importantly, feature importance does not imply causality. A highly important feature is one the model finds informative for prediction, not necessarily one that causes the outcome. Importance can also be affected by correlations between features, data scaling, and model choice.

Overall, the purpose of this graph is model interpretability and prioritization. It helps answer questions such as: Which variables drive the model most? Which inputs deserve closer scrutiny, better data quality, or deeper economic interpretation? It is a key tool for explaining model behavior, validating assumptions, and guiding further analysis or simplification.

----

# Strength & Weakness Over Time

This graph explains which factors contribute positively or negatively to an overall target metric. Its purpose is to separate drivers of strength from drivers of weakness, and to show their relative influence, not to present raw data or forecasts.

The graph is read from left to right along a central baseline. Factors extending to the right represent positive contributions (strengths), meaning they support or improve the target metric. Factors extending to the left represent negative contributions (weaknesses), meaning they reduce or dilute the target metric.

Each bar corresponds to one factor. The length of the bar indicates the relative magnitude of its impact. Longer bars mean the factor has a stronger influence; shorter bars indicate a smaller influence. Length reflects importance within the model context, not certainty or permanence.

Colors encode direction, not quality judgment. Positive colors (for example green) indicate supportive effects, while negative colors (for example red or orange) indicate adverse effects. Neutral tones may be used for reference lines or grouping and do not carry evaluative meaning on their own.

The central vertical line represents a neutral reference point. Factors are measured relative to this baseline, which helps compare opposing effects symmetrically. The graph should be interpreted comparatively: it shows which effects dominate others, not whether the overall outcome is acceptable or optimal.

The ordering of factors (top to bottom) typically reflects descending importance or a logical grouping. This makes it easy to identify the most influential strengths and the most critical weaknesses at a glance.

Overall, the purpose of this graph is diagnostic and prioritizing. It helps answer questions such as: What currently supports the target metric most? What holds it back? Where would improvements or risk mitigation have the greatest effect? As such, it is well suited as a generic explanation tool and as structured input for consistent AI-based interpretation.

----

# Balance Sheet

This graph shows how a company’s balance sheet evolves over time. Its purpose is to illustrate the relationship between assets, liabilities, and equity across multiple years and to make changes in financial structure easy to see at a glance.

The horizontal axis represents time (years). Moving from left to right shows how the company’s balance sheet develops over successive reporting periods. The vertical axis shows monetary values, typically scaled (for example, in thousands or millions), allowing trends and relative magnitudes to be compared over time.

The assets line represents the total resources controlled by the company. An upward movement indicates balance-sheet expansion, while a downward movement indicates contraction. Assets provide the overall scale of the business and act as the upper boundary for equity.

The liabilities line represents obligations to creditors. Its level and trend show how much of the company’s assets are financed by debt or other external claims. A rising liabilities line indicates increasing leverage, while a stable or declining line suggests reduced reliance on external financing.

The shaded equity area represents the residual value attributable to owners, defined as assets minus liabilities. Equity visually fills the space between assets and liabilities, making capital strength intuitive: a wider shaded area indicates stronger capitalization, while a thinner area indicates weaker capital buffers.

Colors and styles help distinguish roles. The assets line is typically emphasized as the total scale of the balance sheet. The liabilities line is visually separated to highlight obligations. The equity area is shaded to communicate stability and buffer capacity rather than precise point values. Color choices do not imply quality judgments; they support readability.

Overall, the purpose of this graph is descriptive and structural. It helps answer questions such as: Is the company growing or shrinking? Is growth driven more by equity or liabilities? Is capital strength improving or deteriorating over time? It does not explain causes, predict future outcomes, or assess risk by itself, but provides essential context for deeper financial and economic analysis.

----

# P&L (Income Statement)

This graph shows how a company’s operating performance evolves over time by comparing revenues and expenses across multiple years. Its purpose is to make profitability dynamics visible: when the business generates profits, when it incurs losses, and how stable or volatile performance is over time.

The horizontal axis represents time (years). Moving from left to right shows how the company’s income statement develops across reporting periods. The vertical axis shows monetary values, typically scaled, allowing revenues, expenses, and results to be compared consistently.

The revenue line represents the company’s total income from operations. An upward trend indicates growth in business activity, while a flat or declining trend indicates stagnation or contraction. Revenues define the upper bound of operating potential.

The expense line represents operating and related costs. Its level and slope indicate the cost structure and how expenses scale with business activity. When expenses rise faster than revenues, profitability comes under pressure; when they grow more slowly, margins improve.

The shaded area between revenues and expenses represents the operating result. A green shaded area indicates profit, where revenues exceed expenses. A red shaded area indicates loss, where expenses exceed revenues. The size of the shaded area reflects the magnitude of profit or loss, not its persistence or sustainability.

Colors and styles separate roles clearly. Revenues and expenses are shown as distinct lines to emphasize comparison, while shaded areas highlight the net outcome. Color does not imply judgment beyond direction (profit versus loss); it serves visual clarity.

Overall, the purpose of this graph is descriptive and diagnostic. It helps answer questions such as: Is the company profitable? When did profitability begin or end? Are revenues growing faster than costs? It does not explain causes, forecast future earnings, or assess risk by itself, but provides essential context for performance analysis and further financial interpretation.

----

# Index

This graph explains how one company’s economic capital ratio evolves over time relative to its industry distribution. Its purpose is comparative: it shows whether the company is positioned above or below typical industry levels, how stable that position is, and how it changes from year to year.

The upper panel shows the industry context. For each year, the vertical blue bars represent the industry distribution of the economic capital ratio (from lower to upper percentiles). The median of the industry is marked by a central line or point, while the top and bottom of the bars indicate higher and lower percentiles. This makes it possible to see what is “normal” for the industry in each year.

The blue line overlaid on the bars represents the company’s own economic capital ratio. Its vertical position relative to the industry bars shows competitive standing. When the line sits above the upper percentiles, the company is structurally stronger than most peers; when it lies near the median, it is typical; when it approaches the lower percentiles, it is comparatively weaker.

Colors and markers separate roles rather than value judgments. The industry distribution is shown in neutral tones to provide context, while the company line is highlighted to draw attention to firm-specific performance. The percentile labels (e.g., 10th, median, 90th) help anchor interpretation but do not imply thresholds or regulatory limits.

The lower panel shows year-over-year absolute changes in the company’s economic capital ratio. Green bars indicate improvements relative to the previous year, while red bars indicate deterioration. The height of each bar reflects the magnitude of change, making volatility and turning points immediately visible.

Overall, the purpose of this graph is benchmarking and trend analysis. It answers questions such as: How strong is the company relative to its industry? Is its position improving or weakening over time? Are changes gradual or abrupt? It does not explain causes or forecast outcomes, but provides a clear, normalized view of competitive capital strength within an industry context.

----