Once a connection with a client is established, the server can receive string text messages from them in JSON format.

### To register with the server for the first time:
	{
		type: "REGISTER",
		username: "",
		password: "",
		email: "",
		picture: "",
		publicKey: (base 64 encoded string),

	}

### To send a text message to another client with a known username:
	{
		type: "TEXT",
		sender: "fromUsername",
		recipient: "toUsername",
		message: "message"
	}

### To unregister and delete client information from the server:
	{
		type: "UNREGISTER",
		username:"",
		password:""
	}

### For a registered client to login to the platform (to log-out, simply request to close connection):
	{
		type: "LOGIN",
		username:"",
		password:""
	}

### To get a list of all users in the system:
	{
		type: "GETALLCONTACTS"
	}


### To search a list of all users in the system for a like term:
	{
		type: "SEARCHCONTACTS"
		search:"query"

	}

### To edit profile (specifically, profile picture or publicKey, as username cannot be changed) details:
	{
		type: "EDIT",
		username:"",
		newPicture:"",
                publicKey: (hexadecimal string),
	}


### To get a chat message history with a given contact. historyDays determines how many days of history will be retrieved (eg 30 for a month of chat messages)
	{
		type: "GETCHATHISTORY",
		myUsername: "", 
		theirUsername: "",
		historyDays: ""
	}


### To get the public key of another user with a given username
	{
		type: "GETPUBLICKEY",
		username: "", 
	}



### To create a new group chat (user will automatically join the group, no need to separately send `JOINGROUP` request)
	{
		type: "CREATEGROUP",
		username: "", 
		groupName: "", 
	}


### To request to join a group chat
	{
		type: "JOINGROUP",
		username: "", 
		groupName: "", 
	}


### To send a text message to a group chat
	{
		type: "GROUPTEXT",
		sender: "", 
		groupName: "",
		message: "",

	}


### To get a list of all groups in the system
	{
		type: "GETALLGROUPS",
	}



### To search a list of all groups in the system for a like term
	{
		type: "SEARCHGROUPS",
		search:"query"
	}



