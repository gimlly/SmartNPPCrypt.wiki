## Decrypt file key
### Request:

    CLA -- 0xb0

    INS -- 0x77

    P1 -- 0x01(decrypt)

    P2 -- 0x00

    LC -- length of encrypted key

    data -- encrypted file key that is used as password to nppCrypt 
### Response:
    data -- decrypted file key