# Farm practices associated with yam yield in Nasarawa State: a reproducible data science analysis

**Group 05** · NSUK Python for Data Science Workshop 2026 · Group project

**Authors:** Emmanuel Sunday, Okirigwe Edwin Akpa, Idenyi David Madu, Khadijat Umar Hassan, Terungwa Atume


## Abstract 
This project examined factors associated with yam yield across Nasarawa State’s 13 LGAs using 2,436 synthetic farm records. After data cleaning and exploration, hypothesis tests, regression and machine learning were applied. Staked farms had higher mean yields than unstaked farms (10.46 vs 8.83 t/ha). Cooperative membership was significantly associated with credit access, while male farmers had slightly higher unadjusted mean yields. Linear regression performed best in cross-validation (R² = 0.629; MAE = 1.426 t/ha). Although the findings demonstrate data science applications in agriculture, synthetic data cannot establish actual farming conditions or causal relationships.

## 1. Introduction and research question
Yam is an important Nigerian staple, supporting food security, income and employment (Verter & Bečvářová, 2015). This project examines factors associated with yam yield across the 13 Local Government Areas (LGAs) of Nasarawa State.

The main research question is:

**Which farm practices are associated with higher yam yield among smallholder farmers in Nasarawa State?**

The analysis focuses on three hypotheses:

**H1:** Farms that stake their yam vines have a higher mean yield than farms that do not.

**H2:** Cooperative members are more likely to have access to credit.

**H3:** Mean yield differs between male and female farmers.

The project uses synthetic data created for the NSUK Python for Data Science Workshop 2026. Although the data represent smallholder white yam farms in Nasarawa State, they are simulated rather than collected through an actual survey. Therefore, findings demonstrate analytical methods, not actual farming conditions or causal relationships.

## 2. Data and cleaning 
### 2.1 The dataset
The project uses synthetic data representing smallholder white yam farms across Nasarawa State’s 13 LGAs during 2021–2025. The dataset contains 2,436 rows and 28 columns, with each row representing one farm in one season. The target variable, `yield_t_per_ha`, measures yield in tonnes per hectare. Other variables cover farmer characteristics, farm practices, environmental conditions and access to agricultural services. Generated for teaching, the data do not represent actual Nasarawa farms. Dataset details and variable definitions are in `data/README.md`.

### 2.2 Data-quality problems and how we fixed them
Table 1 summarises the dataset's data-quality issues and the cleaning actions taken.
**Table 1. Data-quality problems identified and their treatment**

| Problem | Columns affected | Count / extent | How we fixed it |
|---|---|---:|---|
| Duplicate rows | All | 36 | Drop duplicate rows using `drop_duplicates()`. |
| Inconsistent spelling / spaces | `lga` | 49 different LGA labels (not 49 rows) | Remove extra spaces, standardise capitalisation and correct spelling variations. |
| Yes/No written many ways | `staking`, `organic_manure`, `intercropped`, `cooperative_member`, `access_to_credit` | 1,184 non-standard entries across the five columns | Standardise all variations to Yes and No. |
| Male/Female written many ways | `gender` | 241 non-standard entries | Standardise values to Male and Female. |
| Month written many ways | `planting_month` | 568 non-standard entries | Standardise month names to December, January, February, March and April. |
| Numbers stored as text | `fertilizer_kg_per_ha`, `harvest_revenue_naira` | 612 revenue text entries; 3 different invalid fertilizer labels | Convert the columns to numeric values and treat invalid entries as missing. |
| -999 used as a missing code | `rainfall_mm` | 28 | Replace -999 with NaN. |
| Impossible values | `farmer_age`, `farm_size_ha`, `mound_density_per_ha`, `yield_t_per_ha`, `rainfall_mm` | 15 unusual ages, 9 large farms, 7 zero mound densities, 4 zero yields, and 28 rainfall coded -999 | Investigate unusual values and handle invalid values carefully without automatically deleting valid zero yields. |
| Missing values | 9 columns | 794 missing cells | Leave missing values for the model pipeline to fill (Part 6). |
| Leaky columns | `harvest_revenue_naira`, `tubers_harvested_per_ha` | 2 columns; row count not applicable | Never use these columns as model features when predicting pre-harvest yield. |
After cleaning, 2,360 records remained from the original 2,436. Missing values were retained for handling during machine-learning preprocessing.

### 2.3 Leaky variables
To prevent data leakage, `harvest_revenue_naira` and `tubers_harvested_per_ha` were excluded because both contain post-harvest information unavailable when predicting pre-harvest yield.

## 3. Exploratory analysis 
The cleaned dataset contained 2,360 farm records. The mean yam yield was 9.64 tonnes per hectare (t/ha) (SD = 2.94), ranging from 1.50 to 18.70 t/ha, with a median of 9.71 t/ha.

Yield varied across the 13 LGAs. Akwanga recorded the highest mean (11.10 t/ha), followed by Toto (11.00) and Wamba (10.92), while Kokona had the lowest (7.94), closely followed by Keffi (7.95).

Staked farms averaged 10.46 t/ha compared with 8.83 t/ha for unstaked farms. Differences were also observed across seed sources, manure use, intercropping, pest levels and planting months. Certified seed users generally had higher median yields, while lower pest and disease levels were associated with higher yields.

Fertilizer had a moderate positive correlation with yield (r = 0.32), while extension visits, sett weight and weeding count had weaker positive relationships. Rainfall had a weak linear correlation (r = 0.07), but its LOWESS plot showed yield rising up to approximately 1,200–1,400 mm before declining.

Male farmers averaged 9.73 t/ha compared with 9.40 t/ha for female farmers. Differences were also observed in farm size, fertilizer use, extension visits, credit access and staking. These are descriptive patterns and do not establish causal relationships.
**Key findings from the exploratory analysis:**

1. The overall mean yam yield was 9.64 t/ha across 2,360 farms.
2. Akwanga had the highest mean yield (11.10 t/ha), while Kokona had the lowest (7.94 t/ha).
3. Farms using staking had a higher mean yield (10.46 t/ha) than farms not using staking (8.83 t/ha).
4. Fertilizer application had a moderate positive correlation with yield (r = 0.32), while rainfall showed a curved relationship rather than a strong linear one.
5. Male farmers had a slightly higher mean yield (9.73 t/ha) than female farmers (9.40 t/ha), alongside descriptive differences in farm size and agricultural resources.

![Figure 1: Mean yam yield by seed source and staking status, with 95% confidence intervals](../figures/fig1_yield_by_seed_and_staking.png)

## 4. Hypothesis tests
**H1: Staking and yam yield**

Farms that staked their vines had a higher mean yield than farms that did not (difference = 1.63 t/ha, 95% CI [1.40, 1.85]), Welch's t = 13.99, p < .001, Cohen's d = 0.58.

**H2: Cooperative membership and access to credit**

There was a significant association between cooperative membership and access to credit, χ²(1) = 205.63, p < .001, Cramér's V = 0.30. Cooperative members had higher access to credit (40.8%) than non-members (14.6%).

**H3: Gender and yam yield**

Male farmers had a higher mean yam yield (9.73 t/ha) than female farmers (9.40 t/ha), Welch's t = 2.47, p = .014.

**Table 2. Descriptive statistics by staking practice**

| Variable | No staking: Mean | No staking: SD | Staking: Mean | Staking: SD |
|---|---:|---:|---:|---:|
| Yam yield (t/ha) | 8.83 | 2.84 | 10.46 | 2.81 |
| Fertiliser (kg/ha) | 108.84 | 86.26 | 109.46 | 90.64 |
| Farm size (ha) | 1.43 | 1.84 | 1.40 | 0.94 |
| Weeding count | 2.48 | 0.86 | 2.48 | 0.86 |
| Extension visits | 1.11 | 1.28 | 1.55 | 1.48 |

*Note: Values are means and standard deviations (SD).* 

## 5. Regression analysis
Multiple linear regression examined adjusted associations between yam yield and 24 farm, farmer and environmental predictors. The model used 1,846 of the 2,360 cleaned records, explained 53.0% of yield variation (R² = 0.530; adjusted R² = 0.523), and was statistically significant, F(24, 1821) = 85.45, p < .001.

After adjustment, staking was associated with 1.57 t/ha higher yield (95% CI [1.38, 1.76]), and organic manure with 0.88 t/ha higher yield (95% CI [0.68, 1.07]). Compared with saved setts, certified seed and ADP/NGO seed were associated with increases of 2.35 and 1.13 t/ha, respectively. High pest and disease levels were associated with 3.66 t/ha lower yield. All these associations were statistically significant (p < .001).

Intercropping was associated with 0.72 t/ha lower yield, while April planting was associated with 1.22 t/ha lower yield than March. Each additional kilogram of fertilizer per hectare was associated with a 0.011 t/ha increase (all p < .001). These results indicate associations, not causation.

**Model improvement using squared terms**

Adding squared terms for rainfall and mound density improved adjusted R² from 0.523 to 0.599, indicating better explanatory performance and supporting the nonlinear rainfall pattern observed in the exploratory analysis.

**Gender gap: raw and adjusted comparisons**

Female farmers had a lower unadjusted mean yield than males by 0.33 t/ha (p = .014). After adjustment, the difference reversed to +0.20 t/ha (95% CI [-0.01, 0.40], p = .059), which was not statistically significant. This suggests other farm and resource characteristics may contribute to the raw gender gap, but does not establish why.

**Regression assumption checks**

Residual plots broadly supported linearity and constant variance, though some outliers and tail deviations remained. Durbin-Watson (2.026) indicated little autocorrelation, while Omnibus (p = .047) and Jarque-Bera (p = .0485) suggested borderline non-normality. The high condition number (1.13 × 10⁵) raised possible multicollinearity or scaling concerns. Therefore, coefficients should be interpreted cautiously. The model identifies associations in synthetic data, not causal effects or actual outcomes from Nasarawa farms.

![Figure 2: Farm practices associated with yam yield (regression coefficients with 95% CIs)](../figures/fig2_regression_coefficients.png)

## 6. Predicting yield with machine learning 
Machine learning used 23 pre-harvest predictors, excluding post-harvest variables to prevent data leakage. The 2,360 records were split into 80% training and 20% testing sets, with missing values imputed and predictors processed.

Linear regression performed best in five-fold cross-validation (R² = 0.629; MAE = 1.426 t/ha), closely followed by gradient boosting (R² = 0.625). On the test set, linear regression achieved R² = 0.586, MAE = 1.424 t/ha and RMSE = 1.830 t/ha.

Including `tubers_harvested_per_ha` raised cross-validation R² to 0.877, but this post-harvest variable is unsuitable for pre-harvest prediction. LGA, pest and disease levels, fertilizer, staking and seed source were influential predictors, not proven causes. Findings are based on synthetic data, not validated for actual Nasarawa farms.

**Table 3. Comparison of machine-learning models using five-fold cross-validation**
| Model | Mean CV R² | SD of R² | Mean MAE (t/ha) |
|---|---:|---:|---:|
| Baseline (predict the mean) | -0.002 | 0.002 | 2.378 |
| Linear regression | **0.629** | 0.023 | **1.426** |
| Random forest | 0.468 | 0.019 | 1.705 |
| Gradient boosting | 0.625 | 0.013 | 1.440 |

Linear regression performed best in cross-validation, narrowly outperforming gradient boosting. Random forest performed less well, while the baseline had almost no predictive power. Linear regression was therefore selected as the final model.

![Figure 3: Predicted vs actual yield on the test set](../figures/fig3_predicted_vs_actual.png)

![Figure 4: Permutation feature importance](../figures/fig4_feature_importance.png)

## 7. The Streamlit app

The Streamlit application provides four interactive sections for exploring the synthetic yam dataset and predicting yield:

- **Predict one farm:** Enter farm details to estimate yield, total harvest and difference from average yield. A fertiliser what-if chart shows how changing fertiliser use affects predictions.
- **Explore the data:** Compare mean and median yields across farm groups, view farm counts and inspect the first 200 records.
- **About the model:** View the selected Linear Regression model, its test metrics, training size and prediction features.
- **LGA ranking:** Compare average yields and farm counts across the 13 LGAs using charts and a ranking table.

### App screenshots

**Figure 5. Predicting yield for an individual farm**

![Predict one farm tab](../figures/app_prediction.png)

**Figure 6. Exploring yield differences between farm groups**

![Explore the data tab](../figures/app_explore_data.png)

**Figure 7. Model information and test performance**

![About the model tab](../figures/app_about_model.png)

**Figure 8. Average yam yield across LGAs**

![LGA ranking tab](../figures/app_lga_ranking.png)

The application can be run locally from the project root directory using:

`streamlit run app/streamlit_app.py`

The application runs locally through Streamlit. Its synthetic-data predictions are for educational use only, not real farming decisions, and are most reliable within the training-data ranges. Fertiliser what-if results show associations, not causal effects.


## 8. Discussion and limitations
In the synthetic dataset, staking, organic manure and certified seed were associated with higher yields, while high pest and disease levels were associated with lower yields. Akwanga had the highest mean yield across the 13 LGAs, while Kokona had the lowest.

Adding squared rainfall and mound-density terms improved adjusted R² from 0.523 to 0.599, indicating nonlinear relationships. Linear regression performed best in cross-validation (R² = 0.629) and achieved test R² = 0.586, MAE = 1.424 t/ha and RMSE = 1.830 t/ha.

However, the data are synthetic, and associations do not prove causation. Missing values reduced the regression sample to 1,846 records, while predictions are most suitable for farms resembling the training data. The leakage test also demonstrated why post-harvest variables must be excluded from pre-harvest prediction.

Overall, the project demonstrates data science methods for analysing and predicting yam yield. Actual farm data are needed to validate the findings and support practical recommendations.

## 9. Conclusion
This project examined farm practices associated with yam yield using synthetic Nasarawa farm data. Staking was associated with higher yield, while cooperative membership was linked to credit access. The raw gender yield difference was not statistically significant after adjustment. Linear regression achieved the best machine-learning cross-validation performance. However, because the dataset is synthetic, the findings do not establish actual farming conditions in Nasarawa State.
## 10. What we learned as a team

This project developed our skills in data cleaning, visualisation, statistical testing and machine learning. We learned to handle missing values, inconsistent data and data leakage, while recognising that associations do not prove causation. Model comparison highlighted the importance of evaluating prediction accuracy and excluding post-harvest information. Building the Streamlit app also improved our ability to present findings interactively. Overall, we gained practical data science experience and learned to distinguish patterns in synthetic data from conclusions about actual Nasarawa farms.


## References
Verter, N., & Bečvářová, V. (2015). An analysis of yam production in Nigeria. *Acta Universitatis Agriculturae et Silviculturae Mendelianae Brunensis, 63*(2), 659–665. https://doi.org/10.11118/actaun201563020659

## Appendix: reproducibility
- **Repository:** https://github.com/Emmasun1013/nsuk-ds-group-05
- Run: `pip install -r requirements.txt` → open `notebooks/group_project.ipynb` → **Run All** → `streamlit run app/streamlit_app.py`

- AI use: see [docs/AI_USE_STATEMENT.md](../docs/AI_USE_STATEMENT.md)
- Contributions: see [`CONTRIBUTIONS.md`](../CONTRIBUTIONS.md)
