## Individual Contribution Reflection

### Technical Contribution

My primary contribution was building the data pipeline that the rest of the analysis relied on. I evaluated multiple data sources including the IMF Global Debt Database (sparse, debt-only) and the World Bank WDI before selecting the IMF World Economic Outlook (April 2025) as our primary dataset. The original files in the repository contained only debt data with no GDP growth variable, which meant the core debt-growth analysis could not proceed. I sourced the WEO dataset, which provided both variables along with 11 additional macroeconomic indicators across 196 countries from 1980 to 2024.

I wrote the full preprocessing pipeline, including loading the raw WEO file (which required handling its unusual tab-delimited UTF-16LE encoding), reshaping from wide to long format, cleaning missing value markers, merging all indicators, filtering out IMF projections, adding the IMF Advanced/Emerging country classification, and constructing the Reinhart-Rogoff debt bins. This produced the clean CSV that every subsequent analysis section used.

I then conducted the exploratory data analysis, including missingness analysis using missingno matrices sorted by income group to reveal structural gaps in emerging economy reporting, data coverage over time, distributions of debt-to-GDP and GDP growth, and identification of which countries dominate the 90%+ debt bin.

Finally, I carried out the sampling sensitivity analysis, systematically testing how the debt-growth relationship changes under four sample restrictions: advanced vs emerging economies, pre-2008 vs post-2008, minimum data completeness thresholds, and outlier trimming. I produced a summary table showing that mean growth in the 90%+ bin varies substantially across samples but never turns negative, directly addressing our research question.

### Team Collaboration

I pushed my preprocessing and EDA work early so the team had a clean dataset and initial analysis to build from. When coordination stalled mid-project due to overlapping exam schedules, I proposed a concrete work split on Slack, dividing the remaining sections into aggregation/weighting, threshold detection, clustering, and discussion/assembly, which the team adopted and used to allocate responsibilities. I also sourced the WEO dataset after identifying that the original repository data lacked a GDP growth variable, which unblocked the rest of the analysis. Throughout the project I stayed available to answer questions about the data structure and variable definitions when teammates were integrating their work.

### What I Learned

This project taught me how sensitive empirical findings are to decisions that often go unreported. The same dataset produced meaningfully different conclusions depending on which countries were included, which time period was examined, and how averages were computed. I also developed practical skills in working with real macroeconomic panel data, including handling messy file formats and navigating IMF data portals. Working with Git in a team setting was initially frustrating but ultimately valuable. I learned the importance of pushing work early and communicating changes clearly to allow for better collaboration.

An area I would like to develop further is causal inference. Our analysis demonstrates sensitivity in correlational patterns, but we were unable to establish whether high debt causes lower growth or vice versa. Understanding quasi-experimental methods would strengthen future work in this area.

### Commit Links
1. Adding the WEO dataset, the clean CSV, and preprocessing: https://github.com/lse-ds202/group-projects-aggregator-1/compare/0d1211a130cb6a05375919ff2bafe5739ac8ed5a...190db124026f6aa61fee0e43f356f7ca0e106458
2. Adding the EDA and sensitivity analysis: https://github.com/lse-ds202/group-projects-aggregator-1/commit/342ef714d65e01fd2259c45cf7f76b7bf668395d