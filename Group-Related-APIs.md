## Create Group: /group/account/create/{groupName} - (POST)

The user would be able to create a group by sending a POST request to this API. The name of the group would be taken from the URL and the id of the User who would create this group would be decoded from the Auth Header.

## Delete Group: /group/account/delete/{groupId} - (DELETE)

The user would be able to delete a group by sending the DELETE request to this API. The id of the group to be deleted would be taken from the URL. Only the moderator of the group would be able to delete the group, hence the id of the user sending request would be decoded from the Auth Header

## Search Group: /group/search/{groupId} - (GET)

The user would be able to search for a group based on the id of the group by sending a GET request to this API.

## Invite User to Group: /group/invite-user/group/{groupId}/user/{userId} - (POST)

A user would be able to invite other users to a group by sending a POST request on this API. By this, the user would be added to the list of invited users of the group. The id of the group and id of the user are taken from the URL.

## Get currently invited users: /group/account/current-invited-users/{groupId} - (GET)

Moderator would be able to access the list of currently invited users of the group by sending a GET request to this API. From this list of invited users, the moderator would decide either to add the user to a group or reject the invitation.

## Reject invited user: /group/account/reject-invited-user/{groupId}/user/{userId} - (POST)

Moderator can reject an invitation of an user to join the group by sending a POST request to this API. The id of the group and user would be taken from the URL and id of moderator would be decoded from the Auth Token.

## Add user to the group: /group/account/add-user/group/{groupId}/user/{userId} - (POST)

Moderator would be able to add user to the group either directly or from the list of invited users. The id of the group and user would be taken from the URL. The id of the Moderator would be decoded from the Auth Header.

## Remove user from group: /group/account/remove-user/group/{groupId}/user/{userId} - (POST)

The Moderator of the group would be able to remove an user from the group. The id of the group and user would be taken from the URL. The id of the Moderator would be decoded from the Auth Header.

## Assign moderator: /group/account/assign-moderator/group/{groupId}/user/{userId} - (POST)

The Moderator would be able to assign the role of the moderator of the group to any other user present in the group. The id of the group and user would be taken from the URL and id of Moderator would be decoded from the Auth Token.

## Get all members of Group: /group/get-all-users/{groupId} - (GET)

This would give us all the members present in the group

## Create Secure Group: /group/account/create-secure - (POST)

The user would be able to create a group by sending a POST request to this API. The name of the group along with the password to be set would be taken from the json body sent in the post request. The id of the User who would create this group would be decoded from the Auth Header.\
e.g\
{\
 "groupname" : "Groupname",\
 "password" : "grouppassword"\
}

## Set Password for already existing Open Group: /group/account/set-password - (POST)

The user would be able to set a password for an already created group that doesn't have any password set, by sending a POST request to this API. The id of the existing group along with the password to be set would be taken from the json body sent in the post request. The id of the User who is making an attempt to set a password for this group would be decoded from the Auth Header.\
e.g\
{\
 "id" : "Groupid",\
 "password" : "grouppassword"\
}

## Access Group: /group/account/access-group - (POST)

The user trying to access a secure group will be able to send the name of the group they want to access along with the correct password for that group, by sending a POST request to this API. The group id and password would be taken from the json body sent in the post request. he id of the User who trying to access this group would be decoded from the Auth Header.\
e.g\
{\
 "id" : "Groupid",\
 "password" : "grouppassword"\
}

## Change/Modify Group Password: /group/account/change-password - (POST)

The user would be able to change/modify the password of a Group by sending a POST request to this API. The group id along with the oldpassword and newpassword to be set would be taken from the json body sent in the post request. The id of the User making an attempt to change/modify the password for this group would be decoded from the Auth Header.\
e.g\
{\
 "id" : "Groupid",\
 "oldpassword" : "grouppassword",\
 "newpassword" : "groupnewpassword,\
}

## Get all groups created so far: /group/account/all-groups - (GET)

The user would be able to get all groups by sending a GET request to this API.




