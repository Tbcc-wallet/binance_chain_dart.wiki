Welcome to the binance_chain_dart wiki!

# Binance Chain Dart SDK Usage Examples


## Create Wallet
* From mnemonic phrase (random or manually)
```dart
  import 'package:bip39/bip39.dart' as bip39;
  import 'package:binance_chain/binance_chain.dart';
  ....
  var mnemonic = bip39.generateMnemonic();
  var wallet = Wallet.fromMnemonicPhrase(mnemonic, env);
  print(wallet.address);
  print(wallet.privateKey);
  print(wallet.publicKey);
```
* From private key:
```dart
  import 'package:bip39/bip39.dart' as bip39;
  import 'package:binance_chain/binance_chain.dart';
  ....
  var privateKey = '<private key in HEX>';
  var wallet = Wallet(privateKey, env);
  print(wallet.address);
  print(wallet.privateKey);
  print(wallet.publicKey);
```
* **Coming soon: creating a wallet from WIF and .keystore(keystore JSON)**

## HTTP Client (async)

### Basics
All HTPP Client methods returns instance of `APIResponse` class. This class is a convenient query wrapper with useful properties and data models for responses.
For example let's get account info:
```dart 
  var env = BinanceEnvironment.getTestnetEnv();
  var http = HttpApiClient(env: env);
  var response = await http.getAccount('tbnb1.........');
```
`getAccount` method returns `Future<APIResponse<Account>>` object, where Account - type of data model with corresponding properties.
If we're "await" this method, in `response` will be `APIResponse<Account>` object;
So, there is getters of APIResponse:
* `response.statusCode` - returns integer HTTP status code (e.g. 200=Success);
* `response.ok` - returns `true` if request was successful or `false` if no. Based on HTTP status code: `200 -> ok=true`, `other -> ok=false`
* `response.load` - returns instance of corresponding data model. In this example type of `load` will be `Account` and will have corresponding properties.
* `response.error` - returns instance of `Error` class if request was wrong. In case of an request error `response.load` will return empty data model(all properties will be `null`). `Error` class have two properties: `code` - HTTP satus code and `message` - message about error (from Binance API).

To access data from response load use getters of corresponding data model:
```dart
  response.load.address; // address of account 
  response.load.balances; // List<Balance>, balances of account 
  response.load.sequence; // account sequence
``` 
**All data models description available in code docs with links to Binance Api Docs.**
### Getting data from Binance Chain API
```dart
  var testnetEnv = BinanceEnvironment.getTestnetEnv();
  var httpClient = HttpApiClient(env: testnetEnv);
  
  // create wallet from mnemonic phrase
  var wallet = Wallet.fromMnemonicPhrase('mnemonic phrase 12-24 words', testnetEnv)
  // or from private key
  var wallet = Wallet('private key in hexadecimal', testnetEnv)
  
  // get account info
  var account = await httpClient.getAccount('tbnb1v8603f3ene9zd2y44s6czhhjw7sd8gs9v4est4');
  
  // get open orders of account
  var openOrders = await httpClient.getOpenOrders('tbnb1v8603f3ene9zd2y44s6czhhjw7sd8gs9v4est4');
  
  // get order from order id
  var order = await httpClient.getOrder('9D0537108883C68B8F43811B780327CE97D8E01D-2');

  // get order from order id (for mini tokens BEP8)
  var order_mini = await http.getOrderMini('9D0537108883C68B8F43811B780327CE97D8E01D-2');

  // get transactions
  var transactions = await httpClient.getTransacions('tbnb1v8603f3ene9zd2y44s6czhhjw7sd8gs9v4est4');
  
  // get node info
  var nodeInfo = await http.getNodeInfo();
  
  // get order book (market depth)
  var depth = await http.getOrderBook('BNB_BUSD-BD1');

  // get candlestics (k-lines)
  var candlestics = await http.getCandlestickBars(symbol: 'BNB_BUSD-BD1');

  // get candlestics (k-lines) for mini BEP8 tokens
  var candlestics_mini = await http.getCandlestickBarsMini(symbol: 'BHC-3E8M_BUSD-BD1');

  // get tickers 24h for all mini BEP8 tokens
  var tickers_mini = await http.getMiniTickerStats24hr();

  // get tickers 24h for some mini BEP8 token
  var tickerBCH = await http.getMiniTickerStats24hr(symbol:'BHC-3E8M_BUSD-BD1');

  // 

```