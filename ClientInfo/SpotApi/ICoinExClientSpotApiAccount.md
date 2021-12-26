### ICoinExClientSpotApiAccount
`CoinExClient > SpotApi > Account`  
*[generated documentation]*  
*CoinEx account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>CancelWithdrawalAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/064cancel_withdraw](https://github.com/coinexcom/coinex_exchange_api/wiki/064cancel_withdraw)  
</summary>
<p>

```C#  
Task<WebCallResult<bool>> CancelWithdrawalAsync(long withdrawId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`withdrawId`|The id of the withdrawal to cancel|
|`ct`|Cancellation token|

*Cancel a specific withdrawal. Requires API credentials and withdrawal permission on the API key*  

</p>
</details>

***

<details>
<summary>
<b>GetBalancesAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/060balance](https://github.com/coinexcom/coinex_exchange_api/wiki/060balance)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, CoinExBalance>>> GetBalancesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Retrieves a list of balances. Requires API credentials*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/072get_deposit_address](https://github.com/coinexcom/coinex_exchange_api/wiki/072get_deposit_address)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExDepositAddress>> GetDepositAddressAsync(string asset, [Optional] string? smartContractName, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to deposit|
|`smartContractName`|Name of the network to use|
|`ct`|Cancellation token|

*Get the deposit address of an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositHistoryAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/065get_deposit_list](https://github.com/coinexcom/coinex_exchange_api/wiki/065get_deposit_list)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExDeposit>>> GetDepositHistoryAsync([Optional] string? asset, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get history for|
|`page`|The page in the results to retrieve|
|`limit`|The number of results to return per page|
|`ct`|Cancellation token|

*Retrieves a list of deposits. Requires API credentials and withdrawal permission on the API key*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawalHistoryAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/061get_withdraw_list](https://github.com/coinexcom/coinex_exchange_api/wiki/061get_withdraw_list)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExPagedResult<CoinExWithdrawal>>> GetWithdrawalHistoryAsync([Optional] string? asset, [Optional] long? withdrawId, [Optional] int? page, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get history for|
|`withdrawId`|Retrieve a withdrawal with a specific id|
|`page`|The page in the results to retrieve|
|`limit`|The number of results to return per page|
|`ct`|Cancellation token|

*Retrieves a list of withdrawals. Requires API credentials and withdrawal permission on the API key*  

</p>
</details>

***

<details>
<summary>
<b>WithdrawAsync</b>  

[https://github.com/coinexcom/coinex_exchange_api/wiki/062submit_withdraw](https://github.com/coinexcom/coinex_exchange_api/wiki/062submit_withdraw)  
</summary>
<p>

```C#  
Task<WebCallResult<CoinExWithdrawal>> WithdrawAsync(string asset, string address, bool localTransfer, decimal quantity, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to withdraw|
|`address`|The address to withdraw to|
|`localTransfer`|Is it a local transfer between users or onchain|
|`quantity`|The quantity to withdraw. This is the quantity AFTER fees have been deducted. For fee rates see https://www.coinex.com/fees |
|`ct`|Cancellation token|

*Withdraw assets from CoinEx to a specific address. Requires API credentials and withdrawal permission on the API key*  

</p>
</details>
