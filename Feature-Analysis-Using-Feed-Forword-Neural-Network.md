### What data we are working on?
Data is -> Nifty50 5 min OHLC from 2015 to 2021

### What are the features?
We have created the price derived technical indicators for different periods (started from 80 periods) like sma, ema, RSI, volatality, MACD, Bollinger Bands, ATR and some decision points like distance from previous day/week/month/year high/low nad distance from nearest Round Number.
and some statistical properties like kurtosis, skewness etc.

### What was the model?
We have trained the Feed forward neural network model starting from autoencoder for dimentionality reduction and then passing the reduced feuature to FF neural network and then checking the accuracy of prediction of buy and sell.

### Result of the model - 
Model was giving the right perdiction with 67% accuracy which suggests the feature were adding good information as FF nn does not taking acccount of time series component

### Feature need to be added - 
1. Statistical properties.
2. 