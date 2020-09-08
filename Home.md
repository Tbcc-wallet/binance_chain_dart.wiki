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
*
