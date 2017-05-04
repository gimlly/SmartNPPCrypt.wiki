## Check secure channel
### Request:

    CLA -- 0xb0

    INS -- 0x73

    P1 -- length of parameter A

    P2 -- length of pin

    LC -- length of padded data

    data -- parameter A || pin || random padding to length of aes block
### Response:
    data -- length of parameter B || parameter B || random padding to 192(modulus length)