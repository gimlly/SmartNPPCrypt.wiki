APDU commands
1. build secure channel
2. mutual authentication
3. encrypt/decrypt key

First, the plugin and the card have to establish a secure channel. For this, we use the Diffie-Hellman preshared key exchange. This creates a shared session key.

After the session key has been established, we check its validity and check pin.

Then the channel is ready to transmit File encryption keys to the card, which encrypts/decrypts it using secret KEK.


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