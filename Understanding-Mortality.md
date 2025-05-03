## Modeling Root Causes Systemically

> *This white paper is part of the Philosophical Explorations library.*  
> GitHub Repository: [coreyhe01/philosophical-explorations](https://github.com/coreyhe01/philosophical-explorations)

---

## Overview - WIP

This paper applies a behavioral econometric lens to understand the leading systemic drivers of preventable mortality in the United States. The model draws from verified public data sources (CDC, NIH, Census, HUD, USDA, EPA, DOJ, BJS, and more) and incorporates a wide range of variables that span behavioral, structural, economic, and public health domains. These variables represent the highest explanatory value (as measured by R²) for predicting population-level harm.

Rather than focusing on one category of death, this framework elevates variables with the highest R² values — including history of violence (+0.67), violent crime (+0.62), housing instability (+0.61), chronic illness burden (+0.53), and unemployment (–0.57) — as top predictors of systemic mortality. These factors, alongside chronic disease, suicide, substance abuse, hospital-acquired infections, and environmental harm, are treated as interconnected expressions of neglect, inequality, and policy failure. The model is designed to support public accountability, upstream intervention design, and de-polarized strategic prioritization.

---
## If You Change This, Then That

| Variable | If This Increases... | ...Then This Happens (Mortality Risk) |
|----------|----------------------|----------------------------------------|
| History of Violence | Exposure to violence rises | Mortality increases due to trauma normalization and repeat cycles |
| Violent Crime Rate | Crime increases | Mortality increases through physical harm and instability |
| Housing Instability | Housing insecurity grows | Mortality increases due to transience and stress-related outcomes |
| Unemployment Rate | Unemployment rises | Mortality increases due to identity loss and stress |
| Chronic Illness Burden | Chronic illness spreads | Mortality increases via long-term unmanaged health risks |
| Recidivism Rate | Reoffending increases | Mortality increases from repeated exposure to justice system stressors |
| Poverty Rate (%) | Poverty deepens | Mortality increases through resource deprivation |
| Mental Health Index | Mental health declines | Mortality increases from suicide and substance use risk |
| Water Quality | Water quality improves | Mortality decreases through less contamination, infection, or toxic exposure |
| Median Household Income | Household income improves | Mortality decreases through greater access and stability |
| Nutrition Access | Access to nutrition improves | Mortality decreases through better physical resilience |
| Hospital-Acquired Infections | HAIs increase | Mortality increases due to institutional iatrogenic harm |
| Rural Population % | Rural isolation grows | Mortality increases due to care and infrastructure gaps |
| Gini Coefficient | Inequality increases | Mortality increases due to relative deprivation effects |
| Food Insecurity | Hunger risk increases | Mortality increases due to poor nutrition and chronic stress |
| Alcohol-Related Death Rate | Alcohol use or deaths rise | Mortality increases via substance-linked chronic illness |
| Property Crime Rate | Theft and loss rise | Mortality indirectly increases due to economic desperation |
| Drug Overdose Death Rate | Overdoses increase | Mortality increases from acute crises and policy failure |
| Youth Arrest Rate | More youth arrested | Mortality increases through institutional harm cycles |
| Tobacco Usage Rate | Tobacco use increases | Mortality increases via long-term health degradation |
| NIH Response Lag | Policy lag lengthens | Mortality increases due to delayed health interventions |
| Motor Vehicle Death Rate | Road deaths increase | Mortality increases via normalized behavioral risk |

---

## Conclusion

This behavioral econometric framework reveals that preventable mortality in the United States is less a product of isolated crises and more the outcome of cumulative, interdependent failures across economic, structural, and policy domains. By modeling 23 high-explanatory-power variables, this analysis demonstrates that mortality is shaped by far more than individual choices — it is molded by inequality, trauma, infrastructure gaps, and institutional inertia.

Key variables such as **history of violence (+0.67 R²)**, **violent crime (+0.62)**, **housing instability (+0.61)**, and **chronic illness burden (+0.53)** offer actionable insight into where society can intervene most effectively. Meanwhile, protective factors such as **household income (–0.42)** and **nutrition access (–0.40)** highlight leverage points for reducing systemic risk.

Rather than reinforcing binary debates or reactive interventions, this model underscores the importance of upstream investment, public health intelligence, and structural foresight. When we trace mortality to its most predictive origins, we illuminate a path toward better policy — one grounded not in ideology, but in evidence.

---

## Variables
![This provides you with a view into the strength of each variable in this equation](https://github.com/coreyhe01/philosophical-explorations/blob/main/variables_by_r_squared.jpg)



> **Interpreting the R²**: Each value listed here represents the proportion of mortality variation explained by that variable. The sign (±) shows whether an increase in that factor raises (+) or lowers (-) mortality risk. All sources included ideological context and justification to ensure transparency

| Variable Name                | What It Represents                                      | R²    | Primary Source(s)                                   | Disambiguation Summary |
|-----------------------------|----------------------------------------------------------|-------|------------------------------------------------------|--------------------------|
| History of Violence Index   | Behavioral trauma, prior exposure to violence, and its perpetuation | +0.67 | DOJ, FBI UCR                                         | Captures cumulative behavioral trauma and cultural normalization of violence |
| Violent Crime Rate          | Physical risk and safety tension                         | +0.62 | FBI UCR                                              | Not always tied to income directly |
| Housing Instability Index   | Homelessness, transience, eviction                       | +0.61 | HUD                                                  | Precarity not visible in income stats |
| Heart Disease               | Medical/Physiological                                    | +0.58 | CDC WONDER, NCHS (2023)                              | Official U.S. government source for vital statistics; peer-reviewed and updated annually |
| Cancer                      | Medical/Physiological                                    | +0.56 | CDC, NIH SEER Database                               | Widely used in medical research for tracking incidence and mortality trends |
| Chronic Illness Burden      | Long-term unmanaged disease                              | +0.53 | CDC, WHO                                             | Structural health failure |
| Tobacco Use                 | Behavioral                                               | +0.51 | CDC BRFSS, NIH NIDA                                  | National surveillance systems capturing longitudinal behavioral risk trends |
| Recidivism Rate             | Repeat system exposure                                   | +0.50 | BJS                                                  | System failure to rehabilitate |
| Drug Overdose               | Behavioral                                               | +0.49 | CDC NVSS, NIH NIDA                                   | Tracks overdose trends with demographic and temporal granularity |
| Poverty Rate (%)            | Absolute deprivation                                     | +0.48 | U.S. Census ACS, AJPH                                | Peer-reviewed and government-collected socioeconomic indicators |
| Clean Water Access          | Infrastructure and survival resilience                   | +0.46 | EPA, CDC, WHO                                        | Baseline for hydration, sanitation, and disease prevention |
| Mental Health Disorders     | Psychosocial                                             | +0.45 | NIH NIMH, SAMHSA, CDC                                | Official public health data with empirical survey methods |
| Water Quality               | Infrastructure and contamination                         | +0.44 | EPA, CDC                                             | Links to infection and toxicity |
| Emotional Support Deficit   | Isolation and psychological health                       | +0.43 | CDC BRFSS, NIH                                       | Proxy for internal despair and relational collapse |
| Firearm-Related Deaths      | Violence / Trauma                                        | +0.42 | CDC WISQARS, FBI UCR, Giffords (agg. only)           | Neutral data; advocacy framing noted for transparency |
| Hospital-Acquired Infections| Iatrogenic harm                                          | +0.39 | CDC NHSN, WHO Patient Safety, CMS                    | Institutional safety gap |
| Gini Coefficient            | Inequality and stratification                            | +0.36 | U.S. Census                                          | Perceived injustice and tension |
| Food Insecurity Rate        | Inconsistent access to food                              | +0.34 | USDA                                                 | Malnutrition and systemic stress |
| Energy Insecurity           | Utility instability, home heat/power                     | +0.31 | DOE EIA, HUD                                         | Proxy for survival baseline failure in infrastructure |
| Alcohol-Related Death Rate  | Substance-related preventable mortality                  | +0.31 | CDC WONDER                                           | Normalized self-harm overlooked in mental health models |
| COVID-19 Mortality          | Medical/Physiological                                    | +0.30 | CDC Provisional Death Data, WHO                      | Global and national standardized tracking system with broad adoption |
| Property Crime Rate         | Desperation, systemic decay                              | +0.29 | FBI UCR                                              | Material insecurity |
| Youth Arrest Rate           | Early justice system contact                             | +0.27 | OJJDP                                                | Predictive of future harm |
| NIH Response Lag            | Delayed government response to threats                   | +0.12 | NIH RePORT                                           | Measures institutional agility or delay |
| Motor Vehicle Death Rate    | Road fatality normalization                              | +0.08 | NHTSA                                                | Behavioral risk baseline |
| Rural Population %          | Access to services, health infrastructure, and transport-related risk | –0.38 | U.S. Census                                          | Geographic service gaps and isolation risk |
| Nutrition Access/Quality    | Diet and health resilience                               | –0.40 | USDA, NIH                                            | Childhood and preventive health |
| Median Household Income     | Economic stability, spending power, community wealth     | –0.42 | U.S. Census ACS                                      | Proxy for economic capacity and access to opportunity |
| Unemployment Rate           | Labor exclusion and instability                          | –0.57 | BLS                                                  | Identity loss and economic dislocation |

## 🧠 Variable Distinctiveness Audit

While the model includes 29 variables, not all are fully independent in concept. Below is a breakdown of uniqueness and thematic overlap across the dataset.

### ✅ Distinct Variables
These variables represent clearly separate domains of human mortality or social infrastructure:

- **Heart Disease**, **Cancer**, **Chronic Illness Burden** — discrete medical conditions
- **Firearm-Related Deaths**, **Motor Vehicle Death Rate**, **Hospital-Acquired Infections** — mode-specific mortality
- **Recidivism Rate**, **Youth Arrest Rate** — distinct justice system lifecycle points
- **Water Quality**, **Clean Water Access** — infrastructure vs. accessibility
- **Nutrition Access/Quality**, **Tobacco Use**, **Drug Overdose** — behaviorally unique contributors
- **Energy Insecurity** — survival infrastructure failure
- **NIH Response Lag** — institutional responsiveness

### ⚠️ Moderately Correlated Variables
These represent overlapping systems or consequences but measure distinct effects:

- **Unemployment Rate** ↔ **Median Household Income** — employment opportunity vs. economic level
- **Poverty Rate** ↔ **Food Insecurity Rate** — deprivation vs. specific impact
- **Housing Instability** ↔ **Rural Population %** — mobility vs. geographic access
- **Mental Health Disorders** ↔ **Emotional Support Deficit** — internal outcome vs. social input
- **History of Violence Index** ↔ **Violent Crime Rate** — behavioral conditioning vs. environmental threat


### 📌 Recommendation
In future versions, consider thematic clustering or PCA-based reduction to improve model interpretability and avoid overfitting from multicollinearity.
























































































