# Forecasting: Principles and Practice — Rob J. Hyndman and George Athanasopoulos

**Source** · [Third edition](https://otexts.com/fpp3/), OTexts, Melbourne, 2021. Online R and fable edition updated 5 December 2026, consulted 26 December 2026.

**Format**: HTML | **Sections**: 15 | **Depth**: study

## Mental Model

A forecast answers a question posed at a particular time. The user's decision determines the series, level of aggregation, forecast horizon and frequency of issue. Uncertainty usually grows with the distance to the target. ([§1.3](https://otexts.com/fpp3/intro.html#determining-what-to-forecast), [§1.7](https://otexts.com/fpp3/intro.html#sec-perspective))

## Frameworks & Structure

### Compare genuine forecasts at a rolling origin

1. Set the origin T at the end of the available training history. Allow enough initial history to estimate the method. A single holdout should ideally span at least the longest required horizon. ([§5.8](https://otexts.com/fpp3/toolbox.html#training-and-test-sets))
2. **Naïve** carries the latest observation forward. **Seasonal naïve** repeats the latest observed value for the target season. With annual seasonality in monthly data, every future February receives the last February available at T. **Drift** adds h times the historical average change per period to the latest value. ([§5.2](https://otexts.com/fpp3/toolbox.html#sec-simple-methods))
3. Fit on the history through T. Forecast the same target T + h with the competing method and the benchmark. For each, record actual minus forecast. A four-step forecast leaves the three intervening observations unused at that origin. Advance T, expand the history, refit and repeat. For squared error, prefer the lower root mean squared error (RMSE) across origins at the required h. ([§5.10](https://otexts.com/fpp3/toolbox.html#sec-tscv))
4. **Fixed parameters** answer a different question. To evaluate repeated one-step predictions, estimate parameters once on the training set, then update the information available for each prediction with preceding test observations. A single forecast path over the whole test period mixes horizons when its errors are pooled. ([§13.8](https://otexts.com/fpp3/practical.html#sec-training-test))

### Check what was knowable

**Ex ante** regression can use future calendar values known in advance. Forecast unknown predictors or state a scenario. The scenario interval conditions on that path and omits uncertainty about it. Substituting subsequently observed predictors produces an **ex post** diagnostic. Keep the model estimated on the earlier data and the target withheld. Comparing these forecasts helps separate errors in predicting the inputs from errors in the response model. ([§7.6](https://otexts.com/fpp3/regression.html#sec-forecasting-regression), [§10.3](https://otexts.com/fpp3/dynamic-regression.html#forecasting))

Reserve judgmental adjustments for material information missing from the model, such as an unrecorded promotion. Small upward adjustments have often hurt accuracy. Document the additional information, decision rule and justification. Revisit the record as outcomes arrive. ([§6.2](https://otexts.com/fpp3/judgmental.html#sec-judgmental-principles), [§6.7](https://otexts.com/fpp3/judgmental.html#sec-judgmental-adjustments))

### Find structure before choosing a model

- **Seasonality** repeats at a fixed calendar frequency. Cycles vary in duration. STL uses Loess smoothing to separate trend, seasonality and remainder. It requires separate attention to trading days. Seasonal strength approaches one when the remainder variance is small relative to the variance after removing trend. ([§2.3](https://otexts.com/fpp3/graphics.html#sec-tspatterns), [§3.6](https://otexts.com/fpp3/decomposition.html#sec-stl), [§4.3](https://otexts.com/fpp3/features.html#sec-stlfeatures))
- **ETS** specifies error, trend and seasonal components. In Holt–Winters smoothing, choose additive seasonality for roughly constant swings and multiplicative seasonality for swings proportional to level. Multiplicative errors require positive data. With several seasonal periods, STL can separate the components for seasonal naïve forecasts while ETS forecasts the adjusted series. ([§8.3](https://otexts.com/fpp3/exponential-smoothing.html#sec-holt-winters), [§8.6](https://otexts.com/fpp3/exponential-smoothing.html#sec-ets-estimation), [§12.1](https://otexts.com/fpp3/advanced.html#sec-complexseasonality))
- **ARIMA** models serial dependence through autoregression and moving averages after any needed differencing. Dynamic regression allows ARIMA errors alongside predictors. For regression with ARMA errors, check stationarity of response and predictors. Cointegration can permit a levels relationship when a linear combination of nonstationary series is stationary. ([§9.5](https://otexts.com/fpp3/arima.html#sec-non-seasonal-arima), [§10.1](https://otexts.com/fpp3/dynamic-regression.html#estimation))
- **Reconciliation** makes forecasts add up across nested or crossed groups. Minimum Trace (MinT) uses information across levels to minimize the sum of error variances subject to preserving unbiasedness. Individual series can lose accuracy. ([§11.3](https://otexts.com/fpp3/hierarchical-forecasting.html#sec-reconciliation), [§11.6](https://otexts.com/fpp3/hierarchical-forecasting.html#sec-prison))

## Worked Example

For Google's 2015 closing prices, the drift forecast starts with three trading days and expands the training sample one day at a time. One-step cross-validation gives RMSE **11.27**. Residuals from fitting the full sample give **11.15** because estimation used observations beyond earlier origins. Scoring each horizon separately shows RMSE rising from one through eight trading days. ([§5.10, table and Fig. 5.25](https://otexts.com/fpp3/toolbox.html#sec-tscv))

## Decision Rules & Judgment

- Check innovation residuals for zero mean and absence of autocorrelation. Bias and unused information call for repair. Several methods can pass both checks. ([§5.4](https://otexts.com/fpp3/toolbox.html#sec-diagnostics))
- Mean absolute error targets the median and RMSE the mean. Percentage errors become unstable near zero. For seasonal data, mean absolute scaled error (MASE) scales each absolute forecast error by the mean absolute seasonal difference **in training**. A value below one compares with that historical scale. A head-to-head comparison requires the benchmark's errors on the same test cases. ([§5.8](https://otexts.com/fpp3/toolbox.html#sec-accuracy))
- For a central interval with nominal coverage 1 − α, the Winkler score charges its width plus 2/α times the distance outside it. Lower is better. ([§5.9](https://otexts.com/fpp3/toolbox.html#winkler-score))
- With very little history, corrected Akaike information criterion (AICc) can serve as a proxy for one-step out-of-sample mean squared error. Compare within a class and hold ARIMA differencing orders fixed. ETS and ARIMA compute likelihoods differently. Compare them by time series cross-validation when feasible. ([§9.10 and note 3](https://otexts.com/fpp3/arima.html#sec-arima-ets), [§13.7](https://otexts.com/fpp3/practical.html#sec-long-short-ts))

The R examples assume the fpp3 package and sometimes objects created earlier in the same chapter. ([Appendix, Using R](https://otexts.com/fpp3/UsingR.html#r-examples-in-this-book))

## Key Takeaways

1. Forecast frequency and horizon determine different parts of the evaluation.
2. Realized future inputs change the meaning of a historical score.
3. Residual checks diagnose weaknesses. Held-out errors compare predictions.
