# Transaction

## Usage

```
const { Transaction } = require('./lib')
```

## Components
A Metaverse Transaction consists of:

* version
* list of inputs
* list of outputs
* lock_time

Since the Supernova hardfork the default version is 4.

## Decoding
If you have an existing hex encoded transaction you can transform it into a Transaction instance.

```
const transaction = Transaction.decode("0400000002b876d698a8b5c86d2008a0df4abce7d21...")
```

## Encoding
You can encode a Transaction object into a hex encoded string, buffer or as a JSON object.

### Hex encoding
If you want to encode a transaction you will most likely want to have it as a hex encoded string. This is the format that you can use to broadcast it through the explorer or the fullnode sendrawtx function.
```
transaction.toString() // 0400000002b876d698a8b5c86d2008a0df4abce7d219b038307b8d0...
```

### Buffer
```
transaction.toBuffer()
```

### JSON
To see details of the transaction or store it in a database it can be helpful to get it as an object.
```
transaction.toJSON()

{
  "version": 4,
  "inputs": [
    {
      "prevOutId": "2ce5f8d7610424a5180f8d7b3038b019d2e7bc4adfa008206dc8b5a898d676b8",
      "prevOutIndex": 1,
      "script": "[ 3044022069b331762136a4be093d46869758e0c5ff352529ad68a1f90a4188e33e6004df0220667a8c18bb9800fecbfa6a6c7a21ac5677778b7729ae56e94c913b2312a43da901 ] [ 03afa153f4c9ba1bd19ef2f1d765c51e30a4a0705cb61b4efee3c72fc3a11c0e5f ]",
      "sequence": -1
    },
    {
      "prevOutId": "6315ab79d5a07deb2ae414f94dea2b012009bb79583bdf311a667584f851b9b1",
      "prevOutIndex": 0,
      "script": "[ 30440220664e4deb69ba6de51269aa26ac83e22ad2bc132f28613fccd0c7a09130b1830102204129045f4788635e3eec6cdd324aa66f24db033a62927613d1f5bd1852a1041001 ] [ 03afa153f4c9ba1bd19ef2f1d765c51e30a4a0705cb61b4efee3c72fc3a11c0e5f ]",
      "sequence": -1
    }
  ],
  "outputs": [
    {
      "value": 235481340,
      "script": "OP_DUP OP_HASH160 [ 86c84a82fd58727b4215e619215d4596325c69fb ] OP_EQUALVERIFY OP_CHECKSIG",
      "attachment": {
        "type": 0,
        "version": 1
      }
    },
    {
      "value": 105298966,
      "script": "OP_DUP OP_HASH160 [ e7da370944c15306b3809580110b0a6c653ac5a9 ] OP_EQUALVERIFY OP_CHECKSIG",
      "attachment": {
        "type": 0,
        "version": 1
      }
    }
  ],
  "lock_time": 0
}
```



