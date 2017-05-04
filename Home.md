# Welcome to the SmartNPPCrypt wiki!

## Format of APDU commands

### Build secure channel

#### Request:

    CLA -- 0xb0

    INS -- 0x71

    P1 -- length of data

    P2 -- 0x00

    LC -- 0xc0 - length of padded data

    data -- generator^random_b mod modulo || random padding to 192(modulus length)

#### Response:
    data -- length of parameter A || parameter A || random padding to 192(modulus length)

### Check secure channel
#### Request:

    CLA -- 0xb0

    INS -- 0x73

    P1 -- length of parameter A

    P2 -- length of pin

    LC -- length of padded data

    data -- parameter A || pin || random padding to length of aes block
#### Response:
    data -- length of parameter B || parameter B || random padding to 192(modulus length)

### Encrypt/Decrypt file key
#### Request:

    CLA -- 0xb0

    INS -- 0x77

    P1 -- encrypt(0x02)/decrypt(0x01) option

    P2 -- 0x00

    LC -- length of encrypted/decrypted key

    data -- key that is used as password to nppCrypt 
#### Response:
    data -- encrypted/decrypted file key


## Protocol
![protocol](https://docs.google.com/drawings/d/1QxTjEiDLyaPT_kjM16zehSQcTe87AKkR9m0XLqhuZE4/edit)




