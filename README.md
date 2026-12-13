# The Cost of Eating Well

## Food Prices, Healthy Diet Affordability and Food Security in Nigeria (2017--2024), with a 2025 Economic Update

![Project header](assets/header-banner.png)

**A Power BI data story exploring whether people can afford to eat a
healthy diet --- with Nigeria as the primary focus and Benin and Niger
as comparators.**

> When eating well becomes harder to afford, what do food prices and
> food-security indicators reveal about household access to nutritious
> diets?

------------------------------------------------------------------------

## Project Overview

Food affordability is often discussed through inflation figures. This
project looks beyond general inflation to examine the estimated cost of
a healthy diet, the share of people unable to afford one, and the
prevalence of undernourishment.

The analysis focuses on **Nigeria**, with **Benin and Niger** used for
comparison. Annual indicators cover **2017--2024**, while supplementary
National Bureau of Statistics (NBS) data provides selected Nigerian
food-price and economic context through **June 2025**.

The project was prepared as a Week 2 internship project with **Amdor
Analytics**.

## Research Objectives

-   Examine changes in the estimated cost of a healthy diet and its
    affordability.
-   Compare healthy-diet affordability and undernourishment in Nigeria,
    Benin and Niger.
-   Explore food-price conditions and selected food-price movements in
    Nigeria.
-   Provide wider economic context using inflation and employment
    indicators.
-   Identify policy areas that deserve attention based on the findings.

## Research Questions

1.  How did the estimated cost of a healthy diet change in Nigeria
    between 2017 and 2024?
2.  How did the share of people unable to afford a healthy diet change
    over the same period?
3.  How did undernourishment trends compare across Nigeria, Benin and
    Niger?
4.  What do selected NBS food-price comparisons and the 2025 CPI update
    reveal about Nigeria's economic context?
5.  What policy areas could help improve access to affordable,
    nutritious food?

## Tools and Methods

  Area               Tools / approach
  ------------------ ---------------------------------------
  Data preparation   Power Query
  Data modelling     Power BI
  Analysis           DAX measures
  Visualisation      Power BI
  Storytelling       Multi-page, editorial-style dashboard

The annual comparative indicators were analysed separately from the
supplementary monthly NBS food-price data and the 2025 CPI update. This
keeps datasets with different time periods and measurement bases from
being treated as one continuous series.

## Key Findings

### Nigeria: 2017--2024

  ---------------------------------------------------------------------------
  Indicator                        2017               2024             Change
  ------------------ ------------------ ------------------ ------------------
  Estimated cost of              \$2.78             \$4.72         **+69.8%**
  a healthy diet                                           

  Population unable               73.2%              79.3%  **+6.1 percentage
  to afford a                                                        points**
  healthy diet                                             

  Prevalence of                   11.7%              22.2% **+10.5 percentage
  undernourishment                                                   points**
  ---------------------------------------------------------------------------

Healthy-diet cost is measured in constant 2017 PPP dollars per person
per day.

### 2024: Country comparison

-   **Healthy-diet cost:** Niger recorded the highest estimate (\$4.98),
    followed by Nigeria (\$4.72) and Benin (\$3.39).
-   **Unaffordability:** Niger recorded the highest share (86.3%),
    followed by Nigeria (79.3%) and Benin (53.4%).
-   **Undernourishment:** Nigeria recorded the highest prevalence
    (22.2%), compared with Niger (12.9%) and Benin (11.1%).

### Selected NBS food prices

Between December 2023 and December 2024:

-   The national average price of loose brown beans increased by
    approximately **187.3%**.
-   The national average price of medium-size agricultural eggs
    increased by approximately **128.5%**.

These are selected-item comparisons across the stated reference periods,
not a continuous monthly price series.

### 2025 economic update

The June 2025 Food CPI index was **123.42** (2024 = 100). The June 2025
All Items headline inflation rates were **22.22% year-on-year** and
**1.68% month-on-month**. These headline rates are not food-specific
inflation rates.

## Power BI Dashboard

The report is organised into four pages:

1.  **The Cost of Eating Well** --- headline findings, country
    comparison and employment context.
2.  **Affordability & Food Security** --- healthy-diet unaffordability,
    undernourishment and country comparisons.
3.  **Food Prices & Economic Context** --- selected historical NBS food
    prices, December 2024 comparisons and the June 2025 CPI update.
4.  **Research Analysis & Data Checks** --- supporting annual indicators
    and selected monthly food-price records.

### Dashboard previews

Add the exported dashboard screenshots to `assets/` and update the
filenames below if yours differ.

  -----------------------------------------------------------------------------------
  Main story                                Affordability & food security
  ----------------------------------------- -----------------------------------------
  ![Main                                    ![Affordability
  dashboard](assets/dashboard-page-1.png)   dashboard](assets/dashboard-page-2.png)

  -----------------------------------------------------------------------------------

  -----------------------------------------------------------------------------------
  Food prices & economic context            Research analysis & data checks
  ----------------------------------------- -----------------------------------------
  ![Food prices                             ![Research checks
  dashboard](assets/dashboard-page-3.png)   dashboard](assets/dashboard-page-4.png)

  -----------------------------------------------------------------------------------

## Recommendations: Areas for Policy Attention

The findings point to four areas worth considering:

1.  **Strengthen food supply chains:** Improve storage, transportation
    and distribution to reduce avoidable costs and food losses.
2.  **Support vulnerable households:** Consider targeted social
    protection that improves access to nutritious food.
3.  **Promote nutrition-sensitive agriculture:** Encourage the
    production and availability of diverse, nutritious foods.
4.  **Improve food-price monitoring:** Track healthy-diet affordability
    alongside food prices and inflation.

These recommendations are informed by the findings and wider
food-security considerations. They were not interventions directly
tested by this analysis.

## Data Sources

The project draws on annual indicators from FAO, the World Bank and ILO
sources accessed through Our World in Data, alongside supplementary
releases from the **National Bureau of Statistics (NBS), Nigeria**.

The NBS sources used include:

-   Selected Food Price Watch, January 2017--December 2020 (national
    averages).
-   Selected Food Price Watch, December 2024.
-   Consumer Price Index, June 2025, Table 2.

Refer to the dataset register in the documentation workbook for the
dataset-by-dataset coverage and use. Add direct source URLs and access
dates here before publishing if you have them available.

## Project Files

  --------------------------------------------------------------------------------------------------------
  File                                                                 Description
  -------------------------------------------------------------------- -----------------------------------
  `documentation/The_Cost_of_Eating_Well_Dataset_Documentation.xlsx`   Concise dataset register, quality
                                                                       and cleaning notes, and key
                                                                       findings.

  `presentation/Cost_of_Eating_Well_Presentation.pptx`                 Project presentation, including
                                                                       findings, recommendations and
                                                                       dashboard screenshots.

  `powerbi/`                                                           Place the Power BI `.pbix` report
                                                                       here if you intend to share it.

  `assets/`                                                            Header banner and dashboard preview
                                                                       images.
  --------------------------------------------------------------------------------------------------------

## Repository Structure

``` text
the-cost-of-eating-well/
│
├── README.md
│
├── assets/
│   ├── header-banner.png
│   ├── dashboard-page-1.png
│   ├── dashboard-page-2.png
│   ├── dashboard-page-3.png
│   └── dashboard-page-4.png
│
├── documentation/
│   └── The_Cost_of_Eating_Well_Dataset_Documentation.xlsx
│
├── presentation/
│   └── Cost_of_Eating_Well_Presentation.pptx
│
└── powerbi/
    └── Cost_of_Eating_Well.pbix
```

Only add the `.pbix` file if you are comfortable sharing the editable
report. Do not upload source datasets unless their licences and sharing
permissions allow redistribution; link to the original sources where
possible.

## Limitations and Interpretation

-   This is a descriptive analysis. Trends moving together do not
    establish that rising diet costs alone caused undernourishment to
    increase.
-   The undernourishment indicator is an FAO estimate based on a
    smoothed three-year average.
-   The December 2024 NBS comparison uses three reference periods; it is
    not a continuous monthly series.
-   The June 2025 CPI uses a 2024 base year. The Food CPI index must be
    distinguished from All Items headline inflation rates.
-   Employment shares describe the structure of employment; they do not
    directly measure agricultural production or food supply.
-   The analysis does not directly test the effectiveness of the policy
    recommendations.

## Conclusion

The analysis shows that Nigeria's estimated cost of a healthy diet, diet
unaffordability and undernourishment all increased between 2017 and
2024. Comparisons with Benin and Niger reveal that the affordability and
nutrition pressures differ across the three countries.

The broader lesson is that food security is not only about whether food
is available. It is also about whether people can afford and access
nutritious food.

------------------------------------------------------------------------

**Project:** Week 2 \| Amdor Analytics Internship\
**Tools:** Power Query · Power BI · DAX\
**Focus:** Data Analytics · Food Security · Public Policy · Data
Storytelling
