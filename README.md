# blood-pact
## A package of beginner-level blood functions for simple encryption and conversion to bits.

### NOTE: The functions included are extremely simple and should not be used for encryption of sensitive information. This is a personal project, and is not designed to be completely practical.

This package contains the following functions as of `v0.2.0`:

## Binary Conversion Functions

`bin_width_u(val) -> u64`: <br> Takes an unsigned integer of any size up to `u64` and returns the width of its binary value. Examples: <br><br> `bin_width_u(64) == 7` <br> `bin_width_u(457) == 9`

<hr>

`to_bitstr_u(val, [size]) -> str`: <br> Takes an unsigned integer of any size up to `u64` and returns a string containing its binary value. It also has an optional parameter `size`, which allows you to control the length of the outputted string. Examples: <br><br> `to_bitstr_u(64) == "1000000"` <br> `to_bitstr_u(64, 10) == "0001000000"` <br> `to_bitstr_u(457) == "111001001"` <br> `to_bitstr_u(457, 4) == "1001"`

<hr>

`to_bitvec_u(val, [size]) -> Vec<u8>`: <br> Takes an unsigned integer of any size up to `u64` and returns a vector containing its binary value, with bits separated. It also has an optional parameter `size`, which allows you to control the length of the outputted vector. Integers in the vector are of type `u8`. Examples: <br><br> `to_bitvec_u(64) == [1,0,0,0,0,0,0]` <br> `to_bitvec_u(64, 10) == [0,0,0,1,0,0,0,0,0,0]` <br> `to_bitvec_u(457) == [1,1,1,0,0,1,0,0,1]` <br> `to_bitvec_u(457, 4) == [1,0,0,1]`

## Encryption Functions

`xor_u(in, key, [size]) -> str`: <br> Takes two unsigned integers, `in` and `key`, and uses [XOR Encryption](https://en.wikipedia.org/wiki/XOR_cipher) to create a cipher. This function can both encrypt and decrypt, providing `key` is the same. It also has an optional parameter `size`, which allows you to control the length of the outputted string. Examples: <br><br> `xor_u(11, 6) == "1101"` <br> `xor_u(11, 6, 10) == "0000001101"` <br> `xor_u(457, 12) == "111000101"` <br> `xor_u(457, 12, 5) == "00101"`

<hr>


