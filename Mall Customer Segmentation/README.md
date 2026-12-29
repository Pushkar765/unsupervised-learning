# Mall Customer Segmentation

How much can annual income reveal about a customer's spending behaviour? Among the 200 customers examined here, the linear correlation between annual income and spending score is negligible (r ≈ 0.01). Yet two groups whose mean annual incomes differ by scarcely $1,700 exhibit a **65-point disparity in mean spending score**.

This project investigates how consistently three unsupervised learning algorithms distinguish such groups and whether the resulting segments warrant different retail strategies.

## Principal findings

**K-Means yielded five interpretable segments** and narrowly outperformed Ward's hierarchical clustering on all three internal validation measures. The clearest distinction persisted across all three algorithms. Even when DBSCAN merged several lower- and middle-income groups, it continued to distinguish high-income customers with markedly different spending scores.

### Customer profiles

The figures below are arithmetic means for each K-Means segment, expressed in the original units. Income is reported in thousands of dollars. The spending score ranges from 1 to 100.

| Income level | Spending level | Age (years) | Annual income ($000s) | Spending score |
|---|---|---:|---:|---:|
| High | High | 32.7 | 86.5 | 82.1 |
| High | Low | 41.1 | 88.2 | 17.1 |
| Average | Average | 42.7 | 55.3 | 49.5 |
| Low | High | 25.3 | 25.7 | 79.4 |
| Low | Low | 45.2 | 26.3 | 20.9 |

The high-income group with the lowest spending score has the highest mean income of all five segments. A retailer who relied exclusively on income to identify frequent or valuable customers would therefore risk conflating two substantially different groups.

## Analytical approach

1. **Data preparation.** The notebook checks all 200 records for missing values and duplicate rows, neither of which occurs in the supplied data. It removes the customer identifier, renames the source field `Genre` to `Gender`, and encodes its categories for exploratory analysis.
2. **Feature selection.** Histograms, pairwise plots and a correlation heatmap reveal how the variables relate to one another. Although the notebook standardises age, annual income and spending score, only the latter two determine cluster membership. Age subsequently helps characterise each segment.
3. **K-Means.** The elbow curve and silhouette analysis inform the choice of five clusters. The final model uses ten initialisations and a fixed random seed of 42.
4. **Hierarchical clustering.** A dendrogram illustrates the successive mergers under Ward's linkage. Cutting the hierarchy at five clusters permits a direct comparison with K-Means.
5. **DBSCAN.** A nearest-neighbour distance plot and a parameter sweep guide the selection of `eps=0.4` and `min_samples=4`. This configuration identifies three clusters and classifies 14 observations (7%) as noise.

## Model evaluation

| Algorithm | Clusters | Silhouette ↑ | Davies–Bouldin ↓ | Calinski–Harabasz ↑ | Customers evaluated |
|---|---:|---:|---:|---:|---:|
| K-Means | 5 | 0.555 | 0.572 | 248.649 | 200 |
| Hierarchical (Ward) | 5 | 0.554 | 0.578 | 244.410 | 200 |
| DBSCAN | 3 | 0.458 | 0.655 | 132.036 | 186 |

Arrows indicate the preferred direction of each measure. Because the notebook excludes observations labelled as noise when calculating DBSCAN's scores, its results warrant a more qualified comparison. The difference of just 0.001 between the two leading silhouette scores offers little basis for claiming that either method is decisively superior.

## Retail implications and limitations

A retailer could test whether early access to new collections encourages repeat purchases among high-income customers with high spending scores. For their low-scoring counterparts, a survey of product preferences could establish whether the available assortment merits reconsideration.

These proposals remain hypotheses. The dataset contains neither transaction histories nor campaign outcomes, and the spending score has no stated monetary equivalent. Establishing whether a proposed intervention increases revenue would require a controlled trial with a measurable purchase outcome.

## Reproducing the analysis

Open [the HTML report](UL_PR1.html) in a browser to inspect the saved figures and tables. To rerun the analysis, keep [the dataset](Mall_Customers.csv) beside [the notebook](Mall_Customer_Segmentation.ipynb) and open PowerShell in the project directory.

With Python 3.11 installed, run the following commands to create an isolated environment, install the [dependencies](requirements.txt) and launch Jupyter.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook Mall_Customer_Segmentation.ipynb
```

Run all cells in sequence. The final comparison table should reproduce the scores reported above, subject to rounding.
