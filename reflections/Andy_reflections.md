# Individual Contribution Reflection

## Technical Contribution

My primary contributions were the clustering analysis and the literature review, with particular focus on the sampling dimension.

For the clustering analysis, I designed a data-driven approach to grouping countries by structural economic similarity, motivated by the post-HAP literature on cross-country heterogeneity. The aim was to address a dimension of the aggregation question that existing sample restrictions (advanced/emerging, pre/post-2008) could not: whether countries can reasonably be pooled at all. I aggregated the country-year panel to country-level features, selecting eight indicators that captured both long-run levels and volatility (average debt-to-GDP, debt volatility, average GDP growth, growth volatility, average inflation, log GDP per capita, average investment ratio, and current account balance). I applied a log transformation to GDP per capita given its heavy skew and capped inflation to limit the influence of hyperinflation episodes.

After standardising, I ran K-means and chose the number of clusters using both the elbow criterion on within-cluster inertia and silhouette scores, validating the result against an agglomerative clustering with Ward linkage. I visualised the cluster structure using PCA projection and a dendrogram, and computed debt-growth statistics within each cluster. The substantive finding is that the relationship between debt and growth differs across clusters in ways that any pooled estimate necessarily obscures, which connects directly to our research question on aggregation choices.

For the literature review, I focused on extending the discussion beyond the original R&R–HAP dispute by drawing on the subsequent debt-growth literature, including Eberhardt and Presbitero (2015) on cross-country heterogeneity, Panizza and Presbitero (2014) on the limits of pooled estimates, Pescatori, Sandri and Simon (2014) on the absence of a universal threshold, and Égert (2015) on the fragility of the 90% finding. I connected these to our analytical decisions about sampling, particularly how the choice to retain or exclude particular countries and periods interacts with the heterogeneity these papers document.

## Team Collaboration

I contributed to team discussions from the start, including the mentoring session and ongoing Slack coordination on scope and methodology. 

When I took on clustering, I pushed my work to a separate branch first so the team could review the approach before it was merged into the main analysis notebook, and I stayed responsive when teammates were integrating the cluster labels into the combined file.

## What I Learned

The most useful technical lesson was how much interpretive weight a single methodological choice can carry. Choosing eight features over four, log-transforming one variable rather than another, or selecting four clusters instead of three each produced visibly different groupings, and each grouping in turn implied a slightly different story about the debt-growth relationship. This made concrete what the post-HAP literature argues in the abstract: the result is often inseparable from the procedure that produced it.

I also became more comfortable with the practical side of collaborative data work, including working in a shared Git repository, managing branches to avoid overwriting teammates' work, and coordinating handoffs so that one person's output could feed cleanly into another's input. I had not done this in a team setting before and the first few coordination issues were genuinely difficult to navigate.

An area I would like to develop further is the link between unsupervised structure and inference. Clustering surfaces heterogeneity but does not by itself explain it, and translating cluster differences into substantive economic claims required more interpretive work than I expected. Methods that handle heterogeneous treatment effects more formally, such as causal forests or heterogeneous DML, are a natural next step I want to learn properly.
