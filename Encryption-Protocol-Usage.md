We will be using a combination of RSA-DH-AES algorithms to implement our end to end chat messaging protocol.

## Before registering with the server:
* Use **_RSA_** algorithm (1024 bit) to generate your public and private key pair
* Store your private key locally.

## When registering with the server:
* Send your public key in BASE 64 encoding (to shorten it) to server in registration information

## Before starting a new chat with user X:
* Get user X's information from server using GETALLCONTACTS or SEARCHCONTACTS requests. This information will include their public keys.
* Decode other users public keys, as the server will send them in BASE 64 format. Alternatively, you can choose to store it in BASE 64 format like the server, and only decode it before using it.
* Use **_Diffie-Hellman Key Exchange_** algorithm to generate a shared secret using the user X's public key and your private key
* Store shared secret associated with user X locally

## When sending a chat message:
* Before sending, encrypt the message using the **_AES encryption_** algorithm and shared secret key associated with the user you are sending the message to.

## When receiving a message:
* Retrieve shared secret key associated with the user you have received a message from.
* If the shared secret key does not exist:
* * See above section on **"Before starting a new chat with user X"**
* Decrypt the message using the **_AES encryption_** algorithm and shared secret key.