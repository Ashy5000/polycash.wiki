**Transactions**

Transactions on the Polycash network have the ability to send PCSH to an address and/or run any number of smart contracts. They require a `Sender` property equal the public Dilithium3 key corresponding a private key used to sign and send the transaction. There is an additional `Recipient` property that stores the public key to receive PCSH, if the `Amount` property is greater than 0. `Amount`, a 64-bit float, represents the amount of PCSH sent in the transaction. Each transaction also contains a `Timestamp` value, designed as a nonce to prevent duplicate signatures. It also can have a `Body` property that can store arbitrary data. For smart contracts, each transaction contains a `SmartContracts` value, an array of smart contracts. There are two signature values present in the transaction. One is the `SenderSignature`, which is the result of the sender's private key signing the hashed transaction. The other is `BodySignature`, which is an optional signature of the `Body` data, and can be signed by any party. This can be useful for Layer-2 rollups. Also, a transaction has a flag, `FromSmartContract`, which, when set, indicates that the transaction was created by a smart contract.

To hash a transaction, the following string is created and hashed using SHA256:

`SENDER:RECIPIENT:AMOUNT:TIMESTAMP`

SENDER is a string representing the sender's public key, using ASCII encoding only- no Base64 or hex. RECIPIENT represents the recipient's public key in the same manner. AMOUNT shows the amount sent in the transaction. TIMESTAMP is the transaction's `Timestamp` value converted to the number of nanoseconds since the Unix epoch.

A transaction is considered valid IF:
- The `SenderSignature` is a valid signature using the transaction's hash and `Sender` value.
- It does not double spend (more detail in Blockchain section)
- It does not cause integer/floating point overflows/wraparounds