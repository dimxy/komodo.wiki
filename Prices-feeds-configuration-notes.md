# Prices feeds configuration

### What is 'Prices' module
'Prices' module implements the concept of untrusted oracle that allows to retrieve price values for currencies and stocks from publicly available sources and store them in blockchain. Prices module validates the received data rejecting possibly cheating price values.

Prices module might poll several data sources, called feeds, simultanously and stores their returned values along with corresponding symbols.

Later the stored prices values history could be retrieved with 'prices' rpc call as json array.

This note explains how to add prices feeds to the komodod daemon on startup.

### Prices module result processing features

Prices module supports http/https data sources that return result data as json object.
Prices module has a internal parser that support extracting values from the resulting json using RFC 6901 'Json Pointer' addressing. The internal parser can extract the specified value by json pointer or calculate average value for the specified paths in the resulting json.

Prices module also allows to add a custom shared object library that could retrieve values if the internal parser features are not sufficient. The libary should implement a specific function that will be provided with the resulting json and configuration parameters for data retrieving.

### Feeds configuration description
The feed configuration is a string that is passed as -ac_feeds parameter to the komodod daemon on each startup. To make Prices module work there also should be also -ac_cbopret and -ac_cclib=prices parameters.

**An example of the -ac_feeds parameter:**

```
ac_feeds='[{"name":"stocks", "url":"https://api.iextrading.com/1.0/tops/last?symbols=AAPL,ADBE",  "results":[{"symbol":"AAPL","valuepath":"/0/price"}, {"symbol":"ADBE","valuepath":"/1/price"}], "multiplier":1000000, "interval":120 }, {other feed config...}]'
```
The ac_feeds is a quoted string that contains json array of feed configuration objects.
The example configuration has a single feed config that allows to receive ADBE and ADBE stocks symbols from api.iextrading.com web service server. The result data is processed by the internal parser.

The configuration contains some parameters, like "name" under which this configuration will be stored inside the komodod, "url" is the address which will be polled, "results" array that describes how to extract prices values from the resulting json. Each element of "results" has "symbol" property which is the name of the symbols and json pointer in "valuepath" property that points to the value in the resulting json.

There are also "multiplier" parameters, a number that the value will be multiplied by to normalize it and "interval" which is a time in seconds between polls (120 sec is minimum). 


**An example of the -ac_feeds parameter with substitutes:**

```
-ac_feeds='[{"name":"metals", "url":"https://forex-data-feed.swissquote.com/public-quotes/bboquotes/instrument/%s/USD", "substitutes":["XAU","XPT"], "base":"USD", "results":{"averagevaluepaths":["/*/spreadProfilePrices/*/ask","/*/spreadProfilePrices/*/bid"] }, "multiplier":10000, "interval":120 }]'
```

The example configuration has a single feed config that allows to receive XAU_USD and XPT_USD symbols from forex-data-feed.swissquote.com web service server. The result data is processed by the internal parser.
The configuration contains "name" under which this configuration will be stored inside the komodod and "url" which is the address which will be polled. Note that the url has '%s' symbols that mean that on their place will be placed symbols from "substitutes" array, so the poll will be executed two times. Processing of the returned json is described in the "results" object, in this case it denotes that the resulting value is the average value retrieved with json pointers "/*/spreadProfilePrices/*/ask" and "/*/spreadProfilePrices/*/bid". Note '*' in the pointers that means that this is an array of values in the resulting json and all its elements will be used for the average calculation. 

There is also optional "base" parameter which will be added to the price symbol as "XAU_USD" and "XPT_USD". The "base" could be empty if substitutes strings are complete symbols. If "substitutes" parameters are used in configuration, the "result" parameter is an object and it is applied to resulting json object from each poll which is executed for each substitute.

**An example of -ac_feed with custom library:**

```
-ac_feeds='[{"name":"metals", "url":"https://forex-data-feed.swissquote.com/public-quotes/bboquotes/instrument/%s/USD", "substitutes":["XAU","XPT"], "base":"USD", "customlib":"libpricessampleparser.so", "results":{"customdata":"/0/spreadProfilePrices/0/ask"}, "multiplier":10000, "interval":120 }]'
```

The parameters that differentiate this custom parser feed configuration are "customlib" parameter which contains the name of a custom parser shared lib and "customdata" which are arbitraty data that will be passed to the custom library function.
