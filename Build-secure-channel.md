## Build secure channel

### Request:

    CLA -- 0xb0

    INS -- 0x71

    P1 -- length of data

    P2 -- 0x00

    LC -- 0xc0 - length of padded data

    data -- generator^random_b mod modulo || random padding to 192(modulus length)

### Response:
    data -- length of parameter A || parameter A || random padding to 192(modulus length)