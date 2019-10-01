# Prices Feeds Configuration

### What is 'Prices' module
'Prices' module implements the concept of untrusted oracle that allows to retrieve price values for currencies and stocks from publicly available sources and store them in blockchain. Prices module validates the received data rejecting possibly cheating price values.

Prices module might poll several data sources, called feeds, simultanously and stores their returned values along with corresponding symbols.

Later the stored prices values history could be retrieved with 'prices' rpc call as json array.

This note explains how to add prices feeds to the komodod daemon on startup.

### Prices module features

Prices module supports http/https data sources that return result data as json object.
Prices module has a internal parser that support extracting values from the resulting json using RFC 6901 'Json Pointer' addressing. The internal parser 

Prices module allows to add a custom shared object library that could retrieve values if the internal parser features are not sufficient.

### Feeds configuration description