### Request (eg. LOGIN, REGISTER, etc) replies:
	{
		type: "REPLY",
		reply:  RequestType + "SUCCESS" or "FAILURE,
		message: "optionalMessage"
	}

### Text message forwarded from other users:
	{
		type: "TEXT",
		sender:  senderUsername,
		recipient: recipientUsername,
		message: "message",
		timestamp: "yyyy-MM-dd HH:mm:ss",

	}


### GETALLCONTACTS request reply
	{
		type: "REPLY",
		reply:  GETALLCONTACTS + "SUCCESS" or "FAILURE,
		contacts: [ {username: "user1",
                             email: "email1@example.com",
                             publicKey: (hexadecimal string),
                             isLoggedIn: true/false,

                             avatar: "" },
                            {username: "user2",
                             email: "email2@example.com",
                             publicKey: (hexadecimal string),
                             isLoggedIn: true/false,
                             avatar: "" }]
	}

### SEARCHCONTACTS request reply
	{
		type: "REPLY", 
		reply:  SEARCHCONTACTS + "SUCCESS" or "FAILURE, 
		contacts: [ {username: "user1",
                             email: "email1@example.com",
                             publicKey: (hexadecimal string),
                             isLoggedIn: true/false,,
                             avatar: "" },
                            {username: "user2",
                             email: "email2@example.com",
                             publicKey: (hexadecimal string),
                             isLoggedIn: true/false,
                             avatar: "" }]
	}

### GETCHATHISTORY request reply
	{
		type: "REPLY", 
		reply:  GETCHATHISTORY + "SUCCESS" or "FAILURE (+ reason if failure), 
		messages: [ {sender: "senderUsername",
                             recipient: "recipientUsername",
                             message: "msg",
                             timestamp: "yyyy-MM-dd HH:mm:ss"
                             },
                            {sender: "senderUsername",
                             recipient: "recipientUsername",
                             message: "msg",
                             timestamp: "yyyy-MM-dd HH:mm:ss"}]
	}

### GETPUBLICKEY request reply
	{
		type: "REPLY", 
		reply:  GETPUBLICKEY + "SUCCESS" or "FAILURE (+ reason if failure), 
		username: "",
		publicKey: (base 64 string),

	}


### GETALLGROUPS request reply (Server does not return members yet)
	{
		type: "REPLY",
		reply:  GETALLGROUPS + "SUCCESS" or "FAILURE,
		groups: [ {groupName: "groupName1",
                             members: ["username1", "username2", "username3"]                           
                            }, 
                             {groupName: "groupName2",
                             members: ["username3", "username4", "username5"]
                            } ]
	}


### SEARCHGROUPS request reply (DOES NOT WORK YET - server does not return anything)
	{
		type: "REPLY",
		reply:  SEARCHGROUPS + "SUCCESS" or "FAILURE,
		groups: [ {groupName: "groupName1",
                             members: ["username1", "username2", "username3"]                           
                            }, 
                             {groupName: "groupName2",
                             members: ["username3", "username4", "username5"]
                            } ]
	}


### Group text message : (DOES NOT WORK YET - server does not return anything)
	{
		type: "GROUPTEXT",
		sender:  senderUsername,
		groupName: groupName,
		message: "message",
		timestamp: "yyyy-MM-dd HH:mm:ss",
	}

