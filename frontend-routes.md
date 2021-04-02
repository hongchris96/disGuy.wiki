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
  * `DirectMessageList`
    * `DirectMessageListItem`
      * `DirectMessageForm`
      * `DirectMessageShow`
  * `ServerList`
  * `UserShow`

* `/servers`
  * `ServerList`
    * `ServerListItem`
  * `UserNav`

* `/servers/:serverId`
  * `TextChannelList`
    * `TextChannelListItem`
      * `TextChannelMessageForm`
      * `TextChannelMessageShow`
  * `ServerList`
  * `UserNav``
