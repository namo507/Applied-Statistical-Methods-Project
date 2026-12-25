# Forecasting solar irradiance in Rajasthan

Does a weekly solar forecast improve when the model accounts explicitly for a yearly cycle? Our team studied **781 weekly observations** from the Rajasthan 1 series covering 2000–2014. We examined what the instruments measure, how the readings vary together and how much of that variation past readings can help predict.

[Read the 24-page study](Applied_Statistical_Methods_Project_github.pdf)

## Choosing the signal

Global horizontal irradiance (GHI) combines two ways sunlight reaches a horizontal surface. It includes diffuse light from the sky and the direct beam projected onto that surface using the solar zenith angle. This gives the analysis a physical reason to focus on one series, alongside the correlations in the data.

```mermaid
flowchart TD
    A["Direct and diffuse irradiance, sun angle and weather"] --> B["Inspect daily profiles and correlations"]
    B --> C["Select global horizontal irradiance"]
    C --> D["Check distribution and stationarity"]
    C --> E["Aggregate readings by week"]
    D --> F["Compare time series specifications"]
    E --> F
    F --> G["Examine forecast plots and errors"]
```

## Three decisions in the report

| PDF pages | What to look for |
| --- | --- |
| 5–10 | Daily radiation profiles, a correlation heatmap and distribution checks. The best candidate among the curves considered still showed evidence of poor fit. |
| 11–17 | Autoregressive and moving average approaches. The report uses Akaike's information criterion to compare lag orders and explores an ARMA model that combines both processes. |
| 18–22 | A weekly ARIMA model and a seasonal specification with a 52-week period. The fitted examples show what changes when the model includes an annual cycle. |

The seasonal model returned a weekly mean absolute percentage error of **5.927%** in the report. The authors favored the nonseasonal ARIMA fit in that comparison. Establishing how well the choice transfers to another site or year would require testing both models over the same future dates.

The PDF contains the analysis, plots and model output. The raw observations and executable scripts are outside this repository. The closing discussion of neural networks is a literature overview.

## Project team

Namit Shrivastava, Aryan Raj, Yashvardhan Prasad, Vippul Jangira, Chaitanya Balani, Prem Shankar and Mohit Kumar

Applied Statistical Methods (MATH F432) · Department of Mathematics, BITS Pilani · Dr. Sumanta Pasari
