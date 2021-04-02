# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - return a user's profile information show page
* `POST /api/users` - sign up a user

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `servers`
* `GET /api/servers` - show all servers current user is in
* `GET /api/servers/:id` - show one server current user is in
* `POST /api/servers/` - create a new server
* `PATCH /api/servers/:id` - update server information
* `DELETE /api/servers/:id` - delete server

### `textchannels`
* `GET /api/textchannels` - show all text channels in a server
* `GET /api/textchannels/:id` - show current textchannel
* `POST /api/textchannels/` - create a textchannel
* `PATCH /api/textchannels/:id` - update textchannel name
* `DELETE /api/textchannels/:id` - delete textchannel

### `directMessageChannels`
* `GET /api/directMessageChannels` - show all current user's direct messages list
* `GET /api/directMessageChannels/:id` - shows current direct message box
* `POST /api/directMessageChannels` - create a direct message box with another new user
* `DELETE /api/directMessageChannels/:id` - delete conversation


### `directMessages`
* `GET /api/directMessages` - show all of current user's direct messages sent
* `POST /api/directMessages` - write a new message
* `PATCH /api/directMessages/:id` - update message info
* `DELETE /api/directMessages/:id` - delete a message

### `textChannelMessages`
* `GET /api/textChannelMessages` - show all of current user's messages in the text channel
* `POST /api/textChannelMessages` - write a new message
* `PATCH /api/textChannelMessages/:id` - update message info
* `DELETE /api/textChannelMessages/:id` - delete a message

### `sessionServers`
* `POST /api/sessionServers/:id` - join a new server
* `DELETE /api/sessionServers/:id` - leave server