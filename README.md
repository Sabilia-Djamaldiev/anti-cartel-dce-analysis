# Anti-cartel policy preferences — discrete choice experiment

**Master's dissertation · M1 BDEEM · R / econometrics**

This academic study examines how respondents select between alternative anti-cartel enforcement policies. It investigates **stated preferences**, not observed enforcement outcomes.

## Research question

How do people weigh administrative fines, evidence transmission to civil courts, and the treatment of cooperating cartel members when choosing their preferred enforcement policy?

## My contribution and methodology

I developed the R analysis workflow for my dissertation, from screening survey responses to estimating conditional logit models and producing figures and summary tables.

1. **Screen responses:** apply informed-consent, task-completeness, reading-time and age criteria.
2. **Prepare choice data:** reshape 12 two-alternative tasks per respondent to the long format required by the estimator; check that each choice set contains exactly one selected alternative.
3. **Estimate models:** fit conditional logit specifications with policy attributes and interaction terms, clustering standard errors by respondent.
4. **Report results:** produce descriptive tables, coefficient tables, odds ratios, confidence intervals, model comparisons and plots.

**Analytical sample:** 458 respondents × 12 tasks = **5,496 choice decisions**. Each task contributes two policy alternatives to the long-format modelling dataset.

## Selected findings

The conditional logit estimates suggest that evidence transmission to civil courts and high administrative fines are important dimensions of the respondents' choices. Estimated odds ratios reflect **relative selection odds under the model**, conditional on the reference attributes; they are not direct estimates of real-world enforcement effects.

![Selected conditional logit odds ratios](Figures/figure_odds_ratios.png)

*Figure: estimated odds ratios and uncertainty intervals. Consult the model specification before interpreting individual coefficients and interactions.*

## Repository guide

| File | Content |
| --- | --- |
| [`analysis.R`](analysis.R) | Survey quality checks, long-format choice sets, conditional logit models, result exports and graphics |
| [`Figures/`](Figures/) | Selected graphical evidence |
| [`.gitignore`](.gitignore) | Excludes local and potentially sensitive material |

### How to run

1. Install R and the packages `readxl`, `readr`, `dplyr`, `tidyr`, `ggplot2`, `survival`.
2. Work from a directory containing `analysis.R`, `limesurvey.xlsx` and `prolific.csv`.
3. Run `source("analysis.R")`. The script creates the `Tables/` and `Figures/` output folders.

**Reproducibility:** the participant-level survey exports are **not publicly available**, so the numerical results cannot be regenerated from this public repository alone. The code expects the original LimeSurvey column layout and may require adjustment for another export.

## Limitations and reflection

- Hypothetical choices are not a measure of behaviour in real enforcement situations.
- Recruitment and screening criteria limit generalisability.
- Interaction terms require careful interpretation relative to the reference categories.
- I learned to verify the consistency of choice sets before estimation and to report uncertainty alongside effect sizes.

## Demonstrated skills

R data wrangling · Survey quality assurance · Discrete choice modelling · Econometric interpretation · Evidence-based reporting

**Author:** Sabilia Djamaldiev · Behavioral and Digital Economics for Effective Management (BDEEM), Université Marie et Louis Pasteur  
[Professional contact](mailto:sabilia.djamaldiev@edu.univ-fcomte.fr) · [GitHub profile](https://github.com/Sabilia-Djamaldiev)

**Data ethics:** respondent-level survey data and Prolific identifiers are intentionally excluded.
