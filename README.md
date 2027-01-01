# blood-pact
## A package of beginner-level blood functions for simple encryption and conversion to bits.

## NOTE: The functions included are extremely simple and should not be used for encryption of sensitive information. This is a personal project, and is not designed to be completely practical.

This package contains the following functions as of v0.1.0:

<hr>

`to_bitstr_u8(val: u8) -> str`: Converts a u8 variable or value to a `str` of bits. For example: `to_bitstr_u8(50)` returns `"00110010"`.

<hr>

`to_bitvec_u8(val: u8) -> str`: Converts a u8 variable or value to a `Vec<u8>` of bits. For example: `to_bitvec_u8(50)` returns `[0, 0, 1, 1, 0, 0, 1, 0]`.

<hr>

`xor_u8(in: u8, key: u8) -> str`: Encrypts a u8 variable value using [XOR Encryption](https://en.wikipedia.org/wiki/XOR_cipher) with a u8 key. For example `xor_u8(11, 6)` returns `"00001101"`.

<hr>

I know `^` does XOR encryption, but XOR encryption is just a start. I will add more types.
