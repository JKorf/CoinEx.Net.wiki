### ICoinExClientSpotApiExchangeData
`CoinExClient > SpotApi > ExchangeData`  
*[generated documentation]*  
*CoinEx exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAssetsAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/071asset_config](https://github.com/coinexcom/coinex_exchange_api/wiki/071asset_config)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, CoinExAssetConfig>>> GetAssetsAsync([Optional] string? assetType, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`assetType`|Optionally only return a certain type of asset, for example BCH|
|`ct`|Cancellation token|

*Gets the asset configs*  

</p>
</details>

***

<details>
<summary>
<b>GetCurrencyRateAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/070currency_rate](https://github.com/coinexcom/coinex_exchange_api/wiki/070currency_rate)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, decimal>>> GetCurrencyRateAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the exchange rates of currencies*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/024kline](https://github.com/coinexcom/coinex_exchange_api/wiki/024kline)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<CoinExKline>>> GetKlinesAsync(string symbol, KlineInterval interval, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve klines for|
|`interval`|The interval of the candles|
|`limit`|Limit of the number of results|
|`ct`|Cancellation token|

*Retrieves kline data for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningDifficultyAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/0310mining_difficulty](https://github.com/coinexcom/coinex_exchange_api/wiki/0310mining_difficulty)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExMiningDifficulty>> GetMiningDifficultyAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Retrieve the mining difficulty. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/022depth](https://github.com/coinexcom/coinex_exchange_api/wiki/022depth)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExOrderBook>> GetOrderBookAsync(string symbol, int mergeDepth, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve depth data for|
|`mergeDepth`|The depth of merging, based on 8 decimals. 1 mergeDepth will merge the last decimals of all order in the book, 7 will merge the last 7 decimals of all orders together|
|`limit`|The limit of results returned|
|`ct`|Cancellation token|

*Gets the order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolInfoAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/026market_single_info](https://github.com/coinexcom/coinex_exchange_api/wiki/026market_single_info)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, CoinExSymbol>>> GetSymbolInfoAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve data for|
|`ct`|Cancellation token|

*Retrieves market data for the exchange*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolInfoAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/025marketinfo](https://github.com/coinexcom/coinex_exchange_api/wiki/025marketinfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, CoinExSymbol>>> GetSymbolInfoAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Retrieves market data for the exchange*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolsAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/020market](https://github.com/coinexcom/coinex_exchange_api/wiki/020market)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<string>>> GetSymbolsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of symbols active on CoinEx*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/021ticker](https://github.com/coinexcom/coinex_exchange_api/wiki/021ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExSymbolState>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve state for|
|`ct`|Cancellation token|

*Gets the state of a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/021ticker](https://github.com/coinexcom/coinex_exchange_api/wiki/021ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExSymbolStatesList>> GetTickersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the states of all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/023deals](https://github.com/coinexcom/coinex_exchange_api/wiki/023deals)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<CoinExSymbolTrade>>> GetTradeHistoryAsync(string symbol, [Optional] long? fromId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to retrieve data for|
|`fromId`|The id from which on to return trades|
|`ct`|Cancellation token|

*Gets the latest trades for a symbol*  

</p>
</details>
