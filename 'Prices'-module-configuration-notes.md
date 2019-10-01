# Prices feeds configuration

### What is 'Prices' module?
'Prices' module implements the concept of untrusted oracle that allows to retrieve price and rate values for currencies and stocks from publicly available sources and store them in blockchain. Prices module validates the received data using historical data, rejecting possibly cheating prices values.

Prices module might poll several data sources, called feeds, simultanously and stores their returned values along with corresponding prices symbols.

The stored prices values history could be retrieved with 'prices' rpc call as json array.

This note explains how to add prices feeds to the komodod daemon on startup.

### Prices module result processing features

The Prices module supports http/https data sources that return result data as json object.
The Prices module has a internal parser that support extracting values from the resulting json using RFC 6901 'Json Pointer' addressing. The internal parser can extract the specified value by json pointer or calculate average value for the specified paths in the resulting json.

The Prices module also allows to add a custom shared object library that could retrieve values if the internal parser features are not sufficient. The library should implement a specific function that will be provided with the resulting json and configuration parameters for data retrieving.

The Prices module contains a preconfigured feed that always retrieves values for USD_BTC, EUR_BTC and GBP_BTC quotes.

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
The configuration contains "name" under which this configuration will be stored inside the komodod and "url" which is the address which will be polled. Note that the url has '%s' symbols that mean that on their place will be placed symbols from "substitutes" array, so the poll will be executed two times. Processing of the returned json is described in the "results" object, in this case it denotes that the resulting value is the average value retrieved with json pointers `"/*/spreadProfilePrices/*/ask"` and `"/*/spreadProfilePrices/*/bid"`. Note '*' in the pointers that means that this is an array of values in the resulting json and all its elements will be used for the average calculation. 

There is also optional "base" parameter which will be added to the price symbol as "XAU_USD" and "XPT_USD". The "base" could be empty if substitutes strings are complete symbols. If "substitutes" parameters are used in configuration, the "result" parameter is an object and it is applied to resulting json object from each poll which is executed for each substitute.

**An example of -ac_feed with custom library:**

```
-ac_feeds='[{"name":"metals", "url":"https://forex-data-feed.swissquote.com/public-quotes/bboquotes/instrument/%s/USD", "substitutes":["XAU","XPT"], "base":"USD", "customlib":"libpricessampleparser.so", "results":{"customdata":"/0/spreadProfilePrices/0/ask"}, "multiplier":10000, "interval":120 }]'
```

The parameters that differentiate this custom parser feed configuration are "customlib" parameter which contains the name of a custom parser shared lib and "customdata" which are arbitraty data that will be passed to the custom library function.

### List of all -ac_feed parameters

The parameter -ac_feed is a quoted string with json array inside it.
Each array element is an object with several parameters.
The complete parameter list:

parameter | type | description | example 
--- | --- | ---------------------------------------------------------------------- | ----------------------------------- 
"name" | mandatory, string | name of configuration item | `"name":"stocks"` 
"url" | mandatory, string | url of feed web service. The url might contain '%s', in such case there should be a "substitutes" property | with no '%s': `"url":"https://api.iextrading.com/1.0/tops/last?symbols=AAPL,ADBE"`, with %s: `"url":"https://forex-data-feed.swissquote.com/public-quotes/bboquotes/instrument/%s/USD"`
"substitutes" | optional, array of strings | list of strings to substitute in "url" value to make requests. It is supposed that each request returns a single value. If no "substitutes" array in the config, then a poll could return many values | `"substitutes":["XAU","XPT"]`
"base" | optional, string | base symbol to form currency pair like "USD_BTC" | `"base":"BTC"`
"customlib" | optional, string | name of custom parser library | `"customlib":"libmyparser.so"`
"results" | optional, object or array | contains parameters to parse returned json. The "results" is either **object** if "substitutes" is present (so it is applied to each poll result to get one value) or **array** (so it allows to get several values from the json) |
"multiplier" | optional, number | integer multiplier to normalize the value to integer | for forex prices `"multiplier":10000`, for crypto `"multiplier":100000000`
"interval" | optional, number | poll interval in sec, should be more or equal 120 | `"interval":120`

"results" array item members:

name | type | description | example
--- | --- | ------------------------------------------------- | -------------------------------------------------
"symbol" | optional, string | symbol name which value is retrieved | `"symbol":"USD_BTC"`
"valuepath" | optional, string | json pointer to value | `"valuepath":"/BTC/price"`
"averagepaths" | optional, array of strings | list of json pointers to several values. If present, the average value is calculated. In position of array index in the json pointer could be '*' which means to use all the array elements | `"averagepath":["/prices/*/bid", /prices/*/ask"]`
"customdata" | optional, string | arbitrary data passed to custom lib function | `"customlib":"/price"` 

Notes:
* "results" must be array of objects if "substitutes" parameter is NOT used (otherwise it should be just object)
* If no customlib is used then "symbol" should be set
* If no customlib is used then either "valuepath" or "averagepaths" should be set

"results" members, if it is object:

name | type | description | example
--- | --- | ------------------------------------------------- | -------------------------------------------------
"valuepath" | optional, string | json pointer to value | `"valuepath":"/BTC/price"`
"averagepaths" | optional, array of strings | list of json pointers to several values. If present, the average value is calculated. In position of array index in the json pointer could be '*' which means to use all the array elements | `"averagepath":["/prices/*/bid", /prices/*/ask"]`
"customdata" | optional, string | arbitrary data passed to custom lib function | `"customlib":"/price"` 

Notes:
* "results" must be object if "substitutes" parameter is used
* If no customlib is used then either "valuepath" or "averagepaths" should be set in each array item


### Prices custom parser library specification

Custom result parser is a shared library that should be placed with its source code with building instructions in src/cc/priceslibs directory.
The custom library should implement the single C-language function with declaration specified in pricesfeeds.h:
```cpp
extern "C" {
    int pricesJsonParser(const char *sjson /*in*/, const char *symbol /*in*/, const char *customdata, uint32_t multiplier /*in*/, uint32_t *value /*out*/);
}
```
On each call the function should retrieve a single value and place it in the '*value' variable.

The function receives the parameters: string with the returned json, symbol to retrieve, custom data from the configuration (it might be a hint how to find the value in the json) and multiplier used to normalize the value.

The function should return 1 if success and 0 if it could not extract the value.

### References
[RFC901] [JavaScript Object Notation (JSON) Pointer](https://tools.ietf.org/html/rfc6901)