### ICoinExSocketClientSpotStreams
`CoinExClient > SpotApi > SpotStreams`  
*[generated documentation]*  
*Spot streams*
  

***

<details>
<summary>
<b>GetBalancesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/051asset](https://github.com/coinexcom/coinex_exchange_api/wiki/051asset)  
</summary>
<p>

```C#  
Task<CallResult<Dictionary<string, CoinExBalance>>> GetBalancesAsync(IEnumerable<string> assets);  
```  

|Parameter|Description|
|---|---|
|`assets`|The assets to get the balances for, empty for all|

*Get balances of assets. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/046kline](https://github.com/coinexcom/coinex_exchange_api/wiki/046kline)  
</summary>
<p>

```C#  
Task<CallResult<CoinExKline>> GetKlinesAsync(string symbol, KlineInterval interval);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`interval`|The interval of the candles|

*Gets symbol kline data*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/052order](https://github.com/coinexcom/coinex_exchange_api/wiki/052order)  
</summary>
<p>

```C#  
Task<CallResult<CoinExSocketPagedResult<CoinExSocketOrder>>> GetOpenOrdersAsync(string symbol, OrderSide side, int offset, int limit);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get open orders for|
|`side`|Order side|
|`offset`|The offset in the list|
|`limit`|The limit of results|

*Gets a list of open orders for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/044depth](https://github.com/coinexcom/coinex_exchange_api/wiki/044depth)  
</summary>
<p>

```C#  
Task<CallResult<CoinExSocketOrderBook>> GetOrderBookAsync(string symbol, int limit, int mergeDepth);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the order book for|
|`limit`|The limit of results returned|
|`mergeDepth`|The depth of merging, based on 8 decimals. 1 mergeDepth will merge the last decimals of all order in the book, 7 will merge the last 7 decimals of all orders together|

*Get an order book*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/049time](https://github.com/coinexcom/coinex_exchange_api/wiki/049time)  
</summary>
<p>

```C#  
Task<CallResult<DateTime>> GetServerTimeAsync();  
```  

|Parameter|Description|
|---|---|

*Gets the server time*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/053state](https://github.com/coinexcom/coinex_exchange_api/wiki/053state)  
</summary>
<p>

```C#  
Task<CallResult<CoinExSocketSymbolState>> GetTickerAsync(string symbol, int cyclePeriod);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the state for|
|`cyclePeriod`|The period to get data over, specified in seconds. i.e. one minute = 60, one day = 86400|

*Get the symbol ticker*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/045deals](https://github.com/coinexcom/coinex_exchange_api/wiki/045deals)  
</summary>
<p>

```C#  
Task<CallResult<IEnumerable<CoinExSocketSymbolTrade>>> GetTradeHistoryAsync(string symbol, int limit, [Optional] int? fromId);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the trades for|
|`limit`|The limit of trades|
|`fromId`|Return trades since this id|

*Gets the latest trades on a symbol*  

</p>
</details>

***

<details>
<summary>
<b>PingAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/048ping](https://github.com/coinexcom/coinex_exchange_api/wiki/048ping)  
</summary>
<p>

```C#  
Task<CallResult<bool>> PingAsync();  
```  

|Parameter|Description|
|---|---|

*Pings the server*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAllTickerUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/053state](https://github.com/coinexcom/coinex_exchange_api/wiki/053state)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAllTickerUpdatesAsync(Action<DataEvent<IEnumerable<CoinExSocketSymbolState>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to ticker updates for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBalanceUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/051asset](https://github.com/coinexcom/coinex_exchange_api/wiki/051asset)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBalanceUpdatesAsync(Action<DataEvent<IEnumerable<CoinExBalance>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates of your balances, Receives updates whenever the balance for an asset changes*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/046kline](https://github.com/coinexcom/coinex_exchange_api/wiki/046kline)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<IEnumerable<CoinExKline>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to receive updates for|
|`interval`|The interval of the candle to receive updates for|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to kline updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/044depth](https://github.com/coinexcom/coinex_exchange_api/wiki/044depth)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, int limit, int mergeDepth, Action<DataEvent<CoinExSocketOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to receive updates for|
|`limit`|The limit of results to receive in a update|
|`mergeDepth`|The depth of merging, based on 8 decimals. 1 mergeDepth will merge the last decimals of all order in the book, 7 will merge the last 7 decimals of all orders together|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to order book updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/052order](https://github.com/coinexcom/coinex_exchange_api/wiki/052order)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderUpdatesAsync(Action<DataEvent<CoinExSocketOrderUpdate>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates of active orders. Receives updates whenever an order is placed, updated or finished*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/052order](https://github.com/coinexcom/coinex_exchange_api/wiki/052order)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<CoinExSocketOrderUpdate>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to receive order updates from|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates of active orders. Receives updates whenever an order is placed, updated or finished*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/053state](https://github.com/coinexcom/coinex_exchange_api/wiki/053state)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<CoinExSocketSymbolState>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to receive updates for|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to symbol ticker updates for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/045deals](https://github.com/coinexcom/coinex_exchange_api/wiki/045deals)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<IEnumerable<CoinExSocketSymbolTrade>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to receive updates from|
|`onMessage`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to symbol trade updates for a symbol*  

</p>
</details>
