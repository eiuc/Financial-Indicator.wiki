Welcome to the Financial-Indicator wiki!
### 1.RSI,相对强弱指标
df['RSI'] = talib.RSI(df['close'], timeperiod=N) 
![ae2e5d2bec741f9059ca360129ec868](https://user-images.githubusercontent.com/63079631/167444451-0d539060-0c57-4908-a3ff-2da945ef47d2.jpg)

### 2.MOM，动量指标
df['MOM'] = talib.MOM(df['close'], timeperiod=N)
C表示当前的收盘价，Cn表示n天前的收盘价。
![5755411d3cecfed7b10a7617be3d8ab](https://user-images.githubusercontent.com/63079631/167447767-69a3fc38-d5d4-4907-bc58-fbe9312fafbb.jpg)


### 3.指数移动平均
df['EMA_N'] = talib.EMA(df['close'], timeperiod=N)
通过递归方式计算，第一个EMA通常为前N个数的均值α为平滑指数，一般取2/(N+1)
![812ef9936aee11fd668cf6d99741f7e](https://user-images.githubusercontent.com/63079631/167448583-3506045f-75c0-416d-8e19-cca4a237599a.jpg)


### 4.布林带(Bollinger Band)，由压力线、支撑线价格平均线组成，一般情况价格线在压力线和支撑线组成的上下区间中游走，区间位置会随着价格的变化而自动调整。
df['BOLL'] = talib.BBANDS(close, timeperiod=5, nbdevup=2, nbdevdn=2, matype=0)

### 5.MACD 异同移动平均线
TA-Lib库是国外程序员开发，其中MACD对应国内的DIF值；MACDsignal对应国内的DEA值；MACDhist对应国内MACD值的一半，即DIF值-DEA值
df['MACD'], df['MACDsignal'], df['MACDhist'] = talib.MACD(df['close'], fastperiod=6, slowperiod=12, signalperiod=9)

### 6.OBV
df['OBV'] = talib.OBV(df['close'], df['volume'])

### 7.KDJ
KD指标判断股票的超买超卖的现象。在实践中，K线与D线配合J线组成KDJ指标来使用。若无前一天的K或D值，则用50来代替。
<br>![image](https://user-images.githubusercontent.com/63079631/171222197-572e1d21-2b8f-4536-b24c-b794879195ce.png)
<br>![image](https://user-images.githubusercontent.com/63079631/171223891-2ce98d77-42ff-4990-ac3d-709abd9ef269.png)
<br>![image](https://user-images.githubusercontent.com/63079631/171223931-83eed5ec-649c-470a-afe1-912bfd66c661.png)




