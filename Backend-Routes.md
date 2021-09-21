# Backend Routes

##  HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `Session`
* `POST /api/session` logs in user
* `DELETE /api/session` logs out user

### `users`
* `GET /api/users/:id` user page
* `POST /api/users` creates a new user
* `UPDATE /api/users/:id` updates a user's information
* `DELETE /api/users/:id` deletes the user and corresponding information

### `Server`
* `GET /api/servers` all server list
* `GET /api/servers/:id` list of all users and channels in the server
* `POST /api/servers` create a new server
* `UPDATE /api/servers/:id` edit server
* `DELETE /api/servers/:id` delete server

### `Channel` 
* `GET /api/channels/:id` channel name and messages posted
* `POST /api/channels` create a new channel
* `PATCH /api/channels/:id` edit channel information
* `DELETE /api/channels/:id` delete a channel from server

### `Messages`
* `POST /api/messages` create a new message
* `PATCH /api/messages/:id` edit message
* `DELETE /api/messages/:id` delete message