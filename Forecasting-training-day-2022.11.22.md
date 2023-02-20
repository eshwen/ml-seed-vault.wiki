## [Training days] Terminology

- Forecast variable: the variable being forecast, i.e., the dependant variable
- Predictor variable: the variable used for prediction in the forecast, i.e., the independent variable
-  Horizon: the length of time in advance the forecast is required for
- Seasonality: a time series affected by seasonal factors, such as the time of year or day of the week (not strictly meteorological seasons). Seasonality is always a *fixed and known period*
- Cycle: data is cyclic when it exhibits rises and falls that are *not* of fixed frequency
- Feature: any numerical summary of data, e.g., any averages, variances, quantiles, minima, maxima, trend/seasonality strength
- Residual: difference between observed value and fit from model (i.e., on training data)
- Error: difference between observed value and forecast (i.e., on test data)

## Forecasting: Principles and Practice

[Forecasting: Principles and Practice (3rd ed)](https://otexts.com/fpp3/). Got to section 7.2

> The predictability of an event or a quantity depends on several factors including:
> 
> 1. how well we understand the factors that contribute to it;
> 2 .how much data is available;
> 3. how similar the future is to the past;
> 4. whether the forecasts can affect the thing we are trying to forecast.

> Decomposition methods are helpful for studying the trend and seasonal patterns in a time series; these are discussed in Chapter 3. Popular time series models used for forecasting include exponential smoothing models and ARIMA models, discussed in Chapters 8 and 9 respectively.

> When we obtain a forecast, we are estimating the *middle* of the range of possible values the random variable could take. Often, a forecast is accompanied by a **prediction interval** giving a *range* of values the random variable could take with relatively high probability. For example, a 95% prediction interval contains a range of values which should include the actual future value with probability 95%.

^ i.e., we’re getting the expectation and its uncertainty at a given confidence level.

### Methods

Example: electricity demand (ED).

- Explanatory model:

<img width="546" alt="Screenshot 2022-11-22 at 12 00 27 pm" src="https://user-images.githubusercontent.com/24566108/218492374-6654e5a1-a20f-439e-9cb9-6a661edf0242.png">

- Time series model:

<img width="445" alt="Screenshot 2022-11-22 at 12 01 33 pm" src="https://user-images.githubusercontent.com/24566108/218492445-b65100f0-a554-4070-9271-ee11eec45875.png">

- “Mixed” model (aka dynamic regression models, panel data models, longitudinal models, transfer function models):

<img width="611" alt="Screenshot 2022-11-22 at 12 01 44 pm" src="https://user-images.githubusercontent.com/24566108/218492519-dc573e81-d3bc-4ee5-b323-04e6f4c9a871.png">

### Plots

- Standard time series (some metric vs. chronological time)

![fourexamples-1](https://user-images.githubusercontent.com/24566108/218492582-86db2b7b-6bec-4e2a-93d4-0d052dc5c258.png)

- Seasonal (some metric vs. seasonality period, e.g., days of the weeks, months of the year) 

![seasonplot1-1](https://user-images.githubusercontent.com/24566108/218492629-9d7ce416-593d-416c-b468-db4cecb2126d.png)

- Seasonal subseries (metric vs. seasonality period across multiple seasons)

![subseriesplot-1](https://user-images.githubusercontent.com/24566108/218492680-1ae06750-bd25-4c9d-b5ec-eb95da61a291.png)

- Scatter (dependent vs. independent variable with no requirement to join adjacent points)
    - Additional variables/dimensions through colouring and/or sizing points

![edemand2-1](https://user-images.githubusercontent.com/24566108/218492722-bee6057c-ed5e-4f87-901a-18e33b0ac6aa.png)

![27845687-f6c0876e-614e-11e7-972d-dbdc81d85c7f](https://user-images.githubusercontent.com/24566108/218492772-3131a556-d14b-435d-a33c-1e87966c9c23.png)

### Measurements

- Correlation coefficient
    - For linear relationships only

<img width="288" alt="Screenshot 2022-11-22 at 2 54 40 pm" src="https://user-images.githubusercontent.com/24566108/218492848-c7c9806a-741f-4f31-811f-24cfc346fa82.png">

### Decomposition

> In Section [2.3](https://otexts.com/fpp3/tspatterns.html#tspatterns) we discussed three types of time series patterns: trend, seasonality and cycles. When we decompose a time series into components, we usually combine the trend and cycle into a single **trend-cycle** component (often just called the **trend** for simplicity). Thus we can think of a time series as comprising three components: a trend-cycle component, a seasonal component, and a remainder component (containing anything else in the time series). For some time series (e.g., those that are observed at least daily), there can be more than one seasonal component, corresponding to the different seasonal periods.

- Transformations and adjustments
    - Calendar adjustments (remove variations in seasonal data due to calendar effects, e.g., differences in monthly revenue due to months being different lengths)
        - Population adjustments (remove variations due to population increases/decreases)
	- Inflation adjustments (remove variations due to inflation)
	- Mathematical transformations (transform/adjust scale to observe relationships better, e.g., with logarithms/powers)
	    - Adjustments may be required to compensate for bias. When forecasting with transformed data, *median* of forecast distribution may be returned instead of *mean*. Mean is required if aggregating forecast data (e.g., forecasted sales of all a client’s SKUs). See [Bias adjustments](https://otexts.com/fpp3/ftransformations.html#bias-adjustments)

- Moving averages to reduce effects of randomness and see smoother trend-cycle component

- Methods
    - X-11
        - Trend-cycle estimates available for all observations including end points
        - seasonal component is allowed to vary slowly over time
        - handles trading day variation, holiday effects and effects of known predictors
        - Support for additive and multiplicative decomposition
        - tends to be highly robust to outliers and level shifts in the time series
    - SEATS (Seasonal Extraction in ARIMA Time Series)
    - STL (Seasonal and Trend decomposition using Loess)
        - Will handle any type of seasonality, not only monthly/quarterly data
            - seasonal component allowed to change over time, and the rate of change can be controlled by user
            - The smoothness of the trend-cycle can also be controlled by user
            - It can be robust to outliers, so occasional unusual observations will not affect the estimates of trend-cycle and seasonal components. But will affect the remainder component
            - does not handle trading day or calendar variation automatically
            - Only supports additive decomposition

### Training

> Common practice to separate the available data into two portions, **training** and **test** data, where the training data is used to estimate any parameters of a forecasting method and the test data is used to evaluate its accuracy. Because the test data is not used in determining the forecasts, it should provide a reliable indication of how well the model is likely to forecast on new data.

![traintest-1](https://user-images.githubusercontent.com/24566108/218492917-067da96a-92a9-4d43-bb99-85e879921045.png)

> The size of the test set is typically about 20% of the total sample, although this value depends on how long the sample is and how far ahead you want to forecast. The test set should ideally be at least as large as the maximum forecast horizon required. The following points should be noted:
> 	- A model which fits the training data well will not necessarily forecast well.
> 	- A perfect fit can always be obtained by using a model with enough parameters.
> 	- Over-fitting a model to data is just as bad as failing to identify a systematic pattern in the data.

So for forecasting sales of SKUs, potentially use oldest 80% of (clean) sales data to train model, then newest 20% to test it?

### Regression models

> The basic concept is that we forecast the time series of interest  *y* assuming that it has a linear relationship with other time series *x*.

This could be interesting for forecasting sales of new SKUs from clients or SKUs with little (reliable) historical data. So instead of using the historical sales data from a given SKU to predict its future sales, we could use another SKU (or aggregation of similar SKUs) or entirely different variable as the predictor.
