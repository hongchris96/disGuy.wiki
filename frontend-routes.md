## Frontend Routes

* `/`
  * `Splash` 
* `/login`
  * `SessionForm`
* `/signup`
  * `NewUserForm`

* `/users/:userId`
  * `ProfileComponent`

* `/users/directMessages`
  * `DirectMessagesList`
    * `DirectMessagesListItem`
      * `DirectMessagesComponent`
      * `DirectMessageForm`
      * `DirectMessageShow`
  * `ServersList`
  * `UsersList`
    * `UsersListItem`

* `/servers`
  * `ServersList`
    * `ServersListItem`
  * `UserNavBar`

* `/servers/:serverId`
  * `TextChannelsList`
    * `TextChannelsListItem`
      * `TextChannelMessagesComponent`
      * `TextChannelMessageForm`
      * `TextChannelMessageShow`
  * `ServersList`
  * `UserNavBar`
  * `UsersList`
    * `UsersListItem`
