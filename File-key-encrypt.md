## Encrypt file key
### Request:

    CLA -- 0xb0

    INS -- 0x77

    P1 -- 0x02 (encryption)

    P2 -- 0x00

    LC -- length of plaintext key (divisible by 16, usually LC == 32)

    data -- key that is used as password to nppCrypt 
### Response:
    data -- encrypted file key