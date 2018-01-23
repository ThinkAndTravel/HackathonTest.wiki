## Проект складається з таких частин :
* ### [WebAPI](https://github.com/ThinkAndTravel/HackathonTest/tree/master/BitCoin/BitCoin/BitCoin)
Яке збирає інформацію кожну хвилину про курс USD/BTC з таких обмінників 

[Bitstamp](https://www.bitstamp.net) 

[Bitfinex](https://www.bitfinex.com/)

[Kraken](https://www.kraken.com)

Яким чином проводиться збір інформації можна проглянути в [GetRate.cs](https://github.com/ThinkAndTravel/HackathonTest/blob/master/BitCoin/CurrenciesRate/GetRate.cs)
WebAPI опубліковано на [Azure](http://bitcoinweb20180123125040.azurewebsites.net)
* ### БД (MongoDB)
Де зберігаються дані зібрані WebAPI. Ми використовуємо [mLab](https://mlab.com)
* ### Мобільний додаток (Xamarin)
