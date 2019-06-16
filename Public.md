# Public methods

cex.io provides public API that doesn't require your credentials.
**CexCore** package covers them under **CexCore.Data** namespace under **Public** class. In this part of documentation, you will find how to use methods under that class. Note that every return type under both **Public** and **Account** class is **Tuple** with first parameter being **HttpStatusCode** and second parameter being appropriate object representing data from the response.

## Currency limits

```csharp
var currencyLimits = await new Public().GetCurrencyLimitsAsync();
```

Return type of this method is **Tuple<HttpStatusCode, CurrencyLimitsResponse>**

## Ticker

```csharp
using static CexCore.Common.Symbols;
```

```csharp
var ticker = await new CexCore.Data.Public().GetTickerAsync(CryptoCurrency.BTC, Fiat.USD);
```

Return type of this method is **Tuple<HttpStatusCode, TickerResponse>**

## Ticker for all pairs by market

```csharp
using static CexCore.Common.Symbols;
```

```csharp
List<CryptoCurrency> listOfSymbols = new List<CryptoCurrency>();
List<Fiat> listOfFiat = new List<Fiat>();

listOfSymbols.Add(Symbols.CryptoCurrency.BTC);

listOfFiat.Add(Symbols.Fiat.EUR);

var response = await new Public().GetTickersForPairsByMarketAsync(listOfSymbols, listOfFiat);
```

Return type of this method is **Tuple<HttpStatusCode, TickerForPairsResponse>**

## Last price

```csharp
using static CexCore.Common.Symbols;
```

```csharp
var lastPrice = await new Public().GetLastPriceAsync(CryptoCurrency.BTC.ToString(), Fiat.EUR.ToString());
```

Return type of this method is **Tuple<HttpStatusCode, LastPriceResponse>**

## Last prices for given markets

```csharp
using static CexCore.Common.Symbols;
```

```csharp
List<CryptoCurrency> listOfSymbols = new List<CryptoCurrency>();
List<Fiat> listOfFiat = new List<Fiat>();

listOfSymbols.Add(CryptoCurrency.BTC);

listOfFiat.Add(Fiat.EUR);

var tickerByMarket = await new Public().GetTickersForPairsByMarketAsync(listOfSymbols, listOfFiat);
```

Return type of this method is **Tuple<HttpStatusCode, TickersForPairsResponse>**

## Convert

```csharp
using static CexCore.Common.Symbols;
```

```csharp
var converter = new Converter()
{
    Amount = "1"
};

var convertedAmount = await new Public().GetConvertedAmount(
CryptoCurrency.BTG.ToString(), CryptoCurrency.BTC.ToString(), converter);
```

Return type of this method is **Tuple<HttpStatusCode, Converter>**

## Order book

```csharp
using static CexCore.Common.Symbols;
```

```csharp
var orderBook = new OrderBookRequest()
{
    Symbol1 = CryptoCurrency.BTC.ToString(),
    Symbol2 = Fiat.USD.ToString(),
    Depth = 1
};

var orderBook = await new CexCore.Data.Public().GetOrderBook(orderBook);
```

Return type of this method is **Tuple<HttpStatusCode, OrderBookResponse>**

## Trade history

```csharp
using static CexCore.Common.Symbols;
```

```csharp
var tradeHistory = new TradeHistoryRequest()
{
    Symbol1 = "BTC",
    Symbol2 = "USD",
    Since = 1000
};

var trade = await new Public().GetTradeHistory(tradeHistory);
```

Return type of this method is **Tuple<HttpStatusCode, TradeHistoryResponse>**
