Our client communicates with the Server via  HTTP request. 

Following is the API documentation for User related endpoints.

## SignUp: /user/signup - **(POST)** body - {username, password, id, name, oAuth}

The user would be able to signup for the Application by sending a POST request to this endpoint. The body of the POST request would contain the username, name, and password for the account. If the user is an OAuth user, then the value of OAuth should be passed as true, if not, then this field can either be false or not included in the body.

## Login: /user/login - **(POST)** body - {username, password}

The user would be able to login to the application by sending a POST request to this endpoint. The body of the POST request would contain the username and password for the user's account.

## Logout: /user/account/logout - **(POST)** [Header, HttpServletRequest]

The user would be able to logout to the application by sending a POST request to this endpoint.

## Delete Account: /user/account

The user would be able to delete the account by sending a DELETE request to this endpoint. The userID would be decoded from the Auth Token in the Authentication Header.

## Search User: /user/search/{username} - **(GET)**

The user would be able to search for other users by their username or even a sub-string of their username by sending a GET request to this endpoint. The search query string is passed in the URL of the GET request.

## Follow a User: /user/follow/{userId} - **(POST)**

The user would be able to follow another user by sending a POST request to this endpoint. The userId of the User who the current User wants to follow would be passed in the URL of the POST request.

## Unfollow a User: /user/unfollow/{userId} - **(POST)**

The user would be able to unfollow another user by sending a POST request to this endpoint. The userId of the user who the current User wants to unfollow would be passed in the URL of the POST request.

## Find User by ID: /user/account/{userId} - **(GET)**

Anyone would be able to search for users based on their userID by sending a GET request to this endpoint. The userID the User who we would want to find is passed in the URL of the GET request.

## Get Recent contacts: /user/account/recent-contacts - **(GET)**

A User would be able to retrieve the recently contacted users by sending a GET request on this endpoint. The userId of the User who sends this request would be decoded from the Auth Token in the Authentication Header.

## Get User Preferences: /user/account/preference/{preftype} - **(GET)**

The User would able to get its preferences by sending a GET request on this endpoint. The type of preference is sent in the URL of this request.

## Set User Preference: /user/account/preference/{preftype}/{prefvalue} - **(POST)**

The User would be able to set its preferences by sending a POST request to this endpoint. The type and the value of the preference is passed in the URL of this request.

## Set Profile-picture: /user/account/profile-picture - **(POST)**
body - {forUser('default' or userId), profilePictureContents(base64 encoded string), fileName}

