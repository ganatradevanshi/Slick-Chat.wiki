## Delete Message: /message/account/delete-message/{messageId} - (POST) *-> (Should be DELETE, would update later)

The user would be able to delete a message by sending POST request to this API. The id of the message would taken from the URL and id of the User requesting this would be decoded from the Auth Token.

## Get Messages: /message/account/get-messages/{userId} - (GET)

The user would be able to retrieve all the messages with respect to another user by this GET request. The id of the user with whom messages are to be retrieved is taken from URL and the id of the user requesting this can be decoded from Auth Token. 

## Get Group Messages: /message/account/get-group-messages/{groupId} - (GET)

## Create Media Message: /message/media - (POST) - Body {fileName, fileContents, senderId, receiverId)
This API creates a message object with its contents set to a url for the file to be exchanged via the message. **fileContents in the body refers to base64 encoded string of bytes of the file to be sent.** 
Returns a message object with content containing the url to the file