### ICoinExClientSpotApiTrading
`CoinExClient > SpotApi > Trading`  
*[generated documentation]*  
*CoinEx trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/0315cancel_all](https://github.com/coinexcom/coinex_exchange_api/wiki/0315cancel_all)  
</summary>
<p>

```C#  
Task<WebCallResult> CancelAllOrdersAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the orders are on|
|`ct`|Cancellation token|

*Cancels all orders. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>CancelAllStopOrdersAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult> CancelAllStopOrdersAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the orders are on|
|`ct`|Cancellation token|

*Cancels all stop orders. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/035cancel](https://github.com/coinexcom/coinex_exchange_api/wiki/035cancel)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExOrder>> CancelOrderAsync(string symbol, long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is on|
|`orderId`|The id of the order to cancel|
|`ct`|Cancellation token|

*Cancels an order. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetClosedOrdersAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/036finished](https://github.com/coinexcom/coinex_exchange_api/wiki/036finished)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExOrder>>> GetClosedOrdersAsync(string symbol, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve the open orders for|
|`page`|The page of the resulting list|
|`limit`|The number of results per page|
|`ct`|Cancellation token|

*Retrieves a list of executed orders for a symbol in the last 2 days. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/034pending](https://github.com/coinexcom/coinex_exchange_api/wiki/034pending)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExOrder>>> GetOpenOrdersAsync(string symbol, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve the open orders for|
|`page`|The page of the resulting list|
|`limit`|The number of results per page|
|`ct`|Cancellation token|

*Retrieves a list of open orders for a symbol. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenStopOrdersAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/041stop_pending](https://github.com/coinexcom/coinex_exchange_api/wiki/041stop_pending)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExOrder>>> GetOpenStopOrdersAsync(string symbol, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve the open orders for|
|`page`|The page of the resulting list|
|`limit`|The number of results per page|
|`ct`|Cancellation token|

*Retrieves a list of open stop orders for a symbol. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/037order_status](https://github.com/coinexcom/coinex_exchange_api/wiki/037order_status)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExOrder>> GetOrderAsync(string symbol, long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The id of the order to retrieve|
|`ct`|Cancellation token|

*Retrieves details of an order. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderTradesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/0311order_deals](https://github.com/coinexcom/coinex_exchange_api/wiki/0311order_deals)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExOrderTrade>>> GetOrderTradesAsync(long orderId, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order|
|`page`|The page of the resulting list|
|`limit`|The number of results per page|
|`ct`|Cancellation token|

*Retrieves execution details of a specific order. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/039user_deals](https://github.com/coinexcom/coinex_exchange_api/wiki/039user_deals)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExOrderTradeExtended>>> GetUserTradesAsync(string symbol, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve trades for|
|`page`|The page of the resulting list|
|`limit`|The number of results per page|
|`ct`|Cancellation token|

*Gets a list of trades you executed on a specific symbol. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/031limit_order](https://github.com/coinexcom/coinex_exchange_api/wiki/031limit_order)  
[https://github.com/coinexcom/coinex_exchange_api/wiki/032market_order](https://github.com/coinexcom/coinex_exchange_api/wiki/032market_order)  
[https://github.com/coinexcom/coinex_exchange_api/wiki/03111stop_limit_order](https://github.com/coinexcom/coinex_exchange_api/wiki/03111stop_limit_order)  
[https://github.com/coinexcom/coinex_exchange_api/wiki/033IOC_order](https://github.com/coinexcom/coinex_exchange_api/wiki/033IOC_order)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExOrder>> PlaceOrderAsync(string symbol, OrderSide side, OrderType type, decimal quantity, [Optional] decimal? price, [Optional] decimal? stopPrice, [Optional] bool? immediateOrCancel, [Optional] OrderOption? orderOption, [Optional] string? clientId, [Optional] string? sourceId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to place the order for|
|`side`|Order side|
|`type`|Order type|
|`quantity`|The quantity of the order|
|`price`|The price of a single unit of the order|
|`stopPrice`|The stop-price of a single unit of the order|
|`immediateOrCancel`|True if the order should be filled immediately up on placing, otherwise it will be canceled|
|`orderOption`|Option for the order|
|`clientId`|Client id which can be used to match the order|
|`sourceId`|User defined number|
|`ct`|Cancellation token|

*Places an order. This is a single method for multiple place order endpoints. The called endpoint depends on the provided order type.*  

</p>
</details>
