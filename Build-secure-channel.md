The JavaCard needs to be installed in secure environment prior to being used for Key encryption.

## JavaCard installation procedure:

use build.xml provided in the repository, delete other applets from JavaCard.

run ant to create .cap file:

    ant simpleapplet

Installation parameters for card are:
* 4 bytes of PIN
* 16 bytes of pbkdf2 hash of pin (needs to be precomputed from PIN)
* 16 bytes long-term KEK

    gp -install simpleapplet.cap -param 01020304000102030405060708090a0b0c0d0e0fffffffffffffffffffffffffffffffff

## Build secure channel


First, the plugin and the card have to establish a secure channel. For this, we use the Diffie-Hellman preshared key exchange. This creates a shared session key.

After the session key has been established, we check its validity and check pin.

Then the channel is ready to transmit File encryption keys to the card, which encrypts/decrypts it using secret KEK.


### Request:

    CLA -- 0xb0

    INS -- 0x71

    P1 -- length of data

    P2 -- 0x00

    LC -- 0xc0 - length of padded data

    data -- generator^random_b mod modulo || random padding to 192(modulus length)

### Response:
    data -- length of parameter A || parameter A || random padding to 192(modulus length)