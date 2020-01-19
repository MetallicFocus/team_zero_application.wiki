A text message request sent from a sender-client to the server (so that the server can forward it to the recipient-client) is defined in the "JSON Request To Server Manual" WIKI as follows:

{
	type: "TEXT",
	sender: "fromUsername",
	recipient: "toUsername",
	message: "message"
}


The server simply adds a timestamp key-value when forwarding to the recipient-client.
However, the format of the message itself (contents of message: "message") also needs to be defined due to encryption protocols being used. 

## Clients need to parse a received message and determine whether the content within is:
* an initializing message ("I want to start a chat and have created a shared secret key, here is the encrypted secret key")
* an encrypted message for an existing, continued chat where the client already has a shared secret key stored
* an update keys request (IS THIS SECURE!? HOW TO ENSURE ITS THE SAME PERSON?)





