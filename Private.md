# Private/Account methods

cex.io provides private API that require your credentials.
**CexCore** package covers them under **CexCore.Data** namespace under **Account** class. In this part of documentation, you will find how to use methods under that class. Note that every return type under both **Public** and **Account** class is **Tuple** with first parameter being **HttpStatusCode** and second parameter being appropriate object representing data from the response.

## Account balance

```csharp
var accountBalance = new AccountBalanceRequest(userId, apiKey, apiSecret);

var account = new Account();

var balance = await account.GetAccountBalanceAsync(accountBalance);
```

Return type of this method is **Tuple<HttpStatusCode, AccountBalanceResponse>**

## Open orders

```csharp
var baseRequest = new BaseRequest(userId, apiKey, apiSecret);

var openOrders = await new Account().GetOpenOrdersAsync(baseRequest);
```

Return type of this method is **Tuple<HttpStatusCode, OpenOrdersResponse>**

## Open orders by pair

```csharp
var baseRequest = new BaseRequest(userId, apiKey, apiSecret);

var openOrdersByPair = await new Account().GetOpenOrdersByPairAşync("BTC", "USD", baseRequest);
```

Return type of this method is **Tuple<HttpStatusCode, OpenOrdersResponse>**

## Active order status

```csharp
var activeOrderStatus = new ActiveOrderStatusRequest(userId, apiKey, apiSecret);

List<string> list = new List<string>();
list.Add("8550492");
list.Add("8550495");

activeOrderStatus.OrdersList = list.ToArray();

var activeOrders = await new Account().GetActiveOrderStatusAşync(activeOrderStatus);
```

Return type of this method is **Tuple<HttpStatusCode, ActiveOrderStatusResponse>**

## Cancel order

```csharp
var cancelOrderRequest = new CancelOrderRequest(userId, apiKey, apiSecret);

cancelOrderRequest.Id = 12379128;

var cancelOrder = await new Account().CancelOrderAşync(cancelOrderRequest);
```

Return type of this method is **Tuple<HttpStatusCode, CancelOrderResponse>**

## Cancel all orders

```csharp
var baseRequest = new BaseRequest(userId, apiKey, apiSecret);

var cancelAllOrders = await new Account().CancelOrdersForGivenPairAşync("BTC", "USD", baseRequest);
```

Return type of this method is **Tuple<HttpStatusCode, CancelAllOrdersForGivenPairResponse>**

## Place order

Limit order:

```csharp
var placeOrderRequest = new PlaceOrderRequest(userId, apiKey, apiSecret)
{
    Type = "buy",
    Amount = 12,
    Price = 1155.67m
};

var placeOrder = await new Account().PlaceOrderAşync("BTC", "USD", placeOrderRequest);
```

Market order:

```csharp
var placeOrderRequest = new PlaceOrderRequest(userId, apiKey, apiSecret)
{
    Type = "buy",
    Amount = 12,
    OrderType = "market"
};

var placeOrder = await new Account().PlaceOrderAşync("BTC", "USD", placeOrderRequest);
```

Return type of this method is **Tuple<HttpStatusCode, PlaceOrderResponse>**

## Cryptocurreny address

```csharp
var cryptoAddressRequest = new CryptoAddressRequest(userId, apiKey, apiSecret)
{
    Currency = "BTC"
};

var address = await new Account().GetCryptoAddressAşync(cryptoAddressRequest);
```

Return type of this method is **Tuple<HttpStatusCode, CryptoAddressResponse>**

## My fee

```csharp
var request = new BaseRequest(userId, apiKey, apiSecret);

var fee = await new CexCore.Data.Account().GetMyFeeAşync(request);
```

Return type of this method is **Tuple<HttpStatusCode, GetMyFeeResponse>**

## Cancel replace order

```csharp
var cancelReplaceOrderRequest = new CancelReplaceOrderRequest(userId, apiKey, apiSecret)
{
    Type = "buy"
};

var cancel = await new Account().CancelReplaceOrderAsync("BTC", "USD", cancelReplaceOrderRequest);
```

Return type of this method is **Tuple<HttpStatusCode, CancelReplaceOrderResponse>**

## Open position

```csharp
var request = new OpenPositionOrderRequest(userId, apiKey, apiSecret)
{
    Symbol = "BTC",
    MSymbol = "BTC"
};

var openPosition = await new Account().OpenPositionAsync("BTC", "USD", request);
```

Return type of this method is **Tuple<HttpStatusCode, OpenPositionOrderResponse>**

## Close position

```csharp
var request = new ClosePositionRequest(userId, apiKey, apiSecret)
{
    Id = 1290312
};

var closePosition = await new Account().ClosePositionAsync("BTC", "USD", request);
```

Return type of this method is **Tuple<HttpStatusCode, ClosePositionResponse>**
