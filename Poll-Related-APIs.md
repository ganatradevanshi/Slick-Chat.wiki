# APIs for creating, responding to polls

**A poll is a type of message with message type set to "POLL".**

**To create a poll -**
POST - /message/poll - params: {pollQuestion, options (list of strings), senderId, receiverId}
This api returns a message object with type of poll and creates a poll object in the poll mongo collection. (Poll's id is equal to message id)

**To retrieve a poll (object) -**
GET - /message/poll/{pollId, which is equal to messageId returned in the above API}

**To add a response to a poll -**
POST - /message/response - params: {messageId, userId, response (in form of string)}
Adds response for a user.

**To remove a response from a poll -**
POST - /message/delete-response - params: {messageId, userId}
Removes response for a user.
