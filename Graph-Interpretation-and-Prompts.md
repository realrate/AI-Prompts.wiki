## Causal Graph

### Purpose of the Causal Graph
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
