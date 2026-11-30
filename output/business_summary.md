# MarketLane business summary

## Recommendation

The model ranked a higher-purchase group than the simple service rule in this holdout. It may be useful as one input to offline review, alongside known service issues. The score estimates purchase probability; it does not estimate the effect of a service call. The current outreach comparison is observational because the team chose whom to contact.

## Main findings

- Delivered merchandise value in Q4 2025 was 67.9% higher than in Q1 2025. This is a pattern in the data, not proof that seasonality caused the increase.
- In the November and December 2024 comparison, 733 eligible customers bought in both months, 812 bought only in December, and 852 bought only in November. A rule based only on buying last month would miss December-only buyers.
- The holdout purchase rate was 41.9%. The model score bands ranged from 26.6% in the lowest band to 61.2% in the highest band.
- For a limit of 900 selections per month, the model group's average purchase rate was 62.0%; the simple service rule group's was 37.5%.

## Model and limits

The logistic regression was fit with maximum likelihood on July 2024 to September 2025 and evaluated on October to December 2025. Its holdout ROC-AUC was 0.646. Historical customer-month rows repeat the same customers, the data covers only two years, and outreach was not randomly assigned. These results support offline prioritization analysis only; they do not prove that contacting a selected customer changes their purchase behaviour.
