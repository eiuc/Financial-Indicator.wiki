Welcome to the Financial-Indicator wiki!
### 1.RSI,相对强弱指标
df['RSI'] = talib.RSI(df['close'], timeperiod=N) 
![ae2e5d2bec741f9059ca360129ec868](https://user-images.githubusercontent.com/63079631/167444451-0d539060-0c57-4908-a3ff-2da945ef47d2.jpg)

### 2.MOM，动量指标
df['MOM'] = talib.MOM(df['close'], timeperiod=N)
C表示当前收盘价，C表示当前的收盘价，Cn表示n天前的收盘价。
![5755411d3cecfed7b10a7617be3d8ab](https://user-images.githubusercontent.com/63079631/167447767-69a3fc38-d5d4-4907-bc58-fbe9312fafbb.jpg)


### 3.指数移动平均
df['EMA_N'] = talib.EMA(df['close'], timeperiod=N)
通过递归方式计算，第一个EMA通常为前N个数的均值α为平滑指数，一般取2/(N+1)
![812ef9936aee11fd668cf6d99741f7e](https://user-images.githubusercontent.com/63079631/167448583-3506045f-75c0-416d-8e19-cca4a237599a.jpg)

### 4.MACD 异同移动平均线
TA-Lib库是国外程序员开发，其中MACD对应国内的DIF值；MACDsignal对应国内的DEA值；MACDhist对应国内MACD值的一半，即DIF值-DEA值
df['MACD'], df['MACDsignal'], df['MACDhist'] = talib.MACD(df['close'], fastperiod=6, slowperiod=12, signalperiod=9)


