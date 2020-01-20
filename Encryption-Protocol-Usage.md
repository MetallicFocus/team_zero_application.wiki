We will be using a combination of RSA-DH-AES algorithms to implement our end to end chat messaging protocol.

### Before registering with the server:
* Use RSA algorithm to generate your public and private key pair
* Store your private key locally.

### When registering with the server:
* Send your public key to server in registration information

### Before starting a new chat with user X:
* Get user X's information from server using GETALLCONTACTS or SEARCHCONTACTS requests. This information will include their public keys.
* Use Diffie Hellman Key Exchange algorithm to generate a shared secret using the user X's public key and your private key
* Store shared secret associated with user X locally

### When sending a chat message:

### When receiving a message: