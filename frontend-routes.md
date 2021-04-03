## Frontend Routes

* `/`
  * `Splash` 
* `/login`
  * `SessionForm`
* `/signup`
  * `NewUserForm`

* `/users/:userId`
  * `ProfileComponent`

* `/servers`
  * `ServersList`
    * `ServersListItem`
  * `UserNavBar`

* `/servers/users/directMessages`
  * `DirectMessagesList`
    * `DirectMessagesListItem`
      * `DirectMessageForm`
      * `DirectMessageShow`
  * `UsersList`
    * `UsersListItem`

* `/servers/:serverId/:textChannelId`
  * `TextChannelsList`
    * `TextChannelsListItem`
      * `TextChannelMessageForm`
      * `TextChannelMessageShow`
  * `UsersList`
    * `UsersListItem`
