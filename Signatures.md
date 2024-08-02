**Signatures**

A private key may create a signature for any data, which can then be verified with its public key, in the standard asymmetric cryptography pattern. The Polycash blockchain uses Dilithium3 signatures, with a size of 3293 bytes. Signatures are converted into JSON based on the Go language's default `json.Marshal()` function. For example, `0x1234` would be converted into `[18 52]`.