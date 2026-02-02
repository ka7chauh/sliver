# Time series ML algo comparision

****

### 📊 Time Series Forecasting Models – Short Summary Table (2026)

| Model                                 | Algorithm Type                      | Seasonality Handling     | Multiple Features      | Explainability                     | Execution Time  | Hyperparameter Tuning | Best Use Case                                 |
| ------------------------------------- | ----------------------------------- | ------------------------ | ---------------------- | ---------------------------------- | --------------- | --------------------- | --------------------------------------------- |
| **Temporal Fusion Transformer (TFT)** | Deep Learning (Transformer + LSTM)  | ✅ Automatic & complex    | ✅✅✅ (static + dynamic) | ✅ (attention, variable importance) | ❌ Slow training | ❌ Hard                | Large‑scale, multi‑feature, high accuracy     |
| **N‑BEATS / N‑HiTS**                  | Deep Learning (Fully Connected)     | ✅ Implicit               | ⚠ Limited              | ⚠ Partial (trend/season blocks)    | ✅ Medium        | ⚠ Medium              | Long‑horizon, high‑accuracy forecasting       |
| **LightGBM / XGBoost**                | ML (Gradient Boosted Trees)         | ⚠ Manual (lags/rollings) | ✅✅✅ Excellent          | ✅✅ (SHAP)                          | ✅✅ Very fast    | ✅ Easy                | Industry default, scalable forecasting        |
| **Prophet**                           | Statistical (Additive Model)        | ✅✅ Automatic & multiple  | ⚠ Limited regressors   | ✅✅✅ Excellent                      | ✅ Fast          | ✅ Very easy           | Business forecasting & storytelling           |
| **SARIMAX**                           | Statistical (ARIMA + Exogenous)     | ✅ Explicit               | ✅ Yes                  | ✅✅✅ Very high                      | ⚠ Medium        | ❌ Hard                | Strong statistical baseline, regulated setups |
| **ETS / TBATS**                       | Statistical (Exponential Smoothing) | ✅✅✅ Complex              | ❌ No                   | ✅✅✅ Excellent                      | ✅ Fast          | ✅ Auto                | Simple seasonal data, small datasets          |

****
