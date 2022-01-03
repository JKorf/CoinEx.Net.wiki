*[generated documentation]*  
`CoinExClient > SpotApi `  
*Spot API*
  
***
*Get the ISpotClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**ISpotClient ComonSpotClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[ICoinExClientSpotApiAccount](https://github.com/JKorf/CoinEx.Net/wiki/ICoinExClientSpotApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[ICoinExClientSpotApiExchangeData](https://github.com/JKorf/CoinEx.Net/wiki/ICoinExClientSpotApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[ICoinExClientSpotApiTrading](https://github.com/JKorf/CoinEx.Net/wiki/ICoinExClientSpotApiTrading) Trading { get; }**  
