### Request (eg. LOGIN, REGISTER, etc) replies:
	{
		type: "REPLY"
		reply:  RequestType + "SUCCESS" or "FAILURE
		message: "optionalMessage"
	}

### Text message forwarded from other users:
	{
		type: "TEXT"
		sender:  senderUsername
		recipient: recipientUsername
		message: "message"
		timestamp: "dd.MM.yyyy HH:mm:ss"

	}


### GETALLCONTACTS request reply
	{
		type: "REPLY"
		reply:  GETALLCONTACTS + "SUCCESS" or "FAILURE
		contacts: [ {username: "user1",
                             email: "email1@example.com",
                             isLoggedIn: true/false,
                             avatar: "" },
                            {username: "user2",
                             email: "email2@example.com",
                             isLoggedIn: true/false,
                             avatar: "" }]
	}

### SEARCHCONTACTS request reply
	{
		type: "REPLY"
		reply:  SEARCHCONTACTS + "SUCCESS" or "FAILURE
		contacts: [ {username: "user1",
                             email: "email1@example.com",
                             isLoggedIn: true/false,
                             avatar: "" },
                            {username: "user2",
                             email: "email2@example.com",
                             isLoggedIn: true/false,
                             avatar: "" }]
	}


