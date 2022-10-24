# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `DELETE /api/users/:id` - destroy user
+ `GET /api/users` -  finds users
+ `PATCH /api/users/:id` - updates user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns relevant servers
+ `GET /api/servers/:id` - returns server
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - edit a server
+ `DELETE /api/server/:id` - destroy a server

### `friends`
+ `GET /api/friends` - returns friends
+ `DELETE /api/friends/:id` - removes friend

### `members` 
+ `GET /api/server/:id/members` - returns server members
+ `DELETE /api/server/:id/members/:id` - destroy a server member
+ `POST /api/server/:id/members` - adds a member

### `channels` 
+ `GET /api/server/:id/channels` - returns server channels
+ `GET /api/server/:id/channels/:id` - returns specific channel
+ `DELETE /api/server/:id/channels/:id` - destroy a channel
+ `POST /api/server/:id/channels` - adds a channel

### `messages` 
+ `GET /api/server/:id/channels/:id/messages/:id` - returns a message
+ `GET /api/server/:id/channels/:id/messages` - returns messages
+ `DELETE /api/server/:id/channels/:id/messages/:id` - destroy a message
+ `POST /api/server/:id/channels/:id/messages` - create a message
+ `PATCH /api/server/:id/channels/:id/messages/:id` - edit a message

### `roles`
+ `GET /api/server/:id/roles` - returns server roles
+ `GET /api/server/:id/roles/:id` - returns specific roles
+ `DELETE /api/server/:id/roles/:id` - destroy a role
+ `POST /api/server/:id/roles` - adds a role
+ `PATCH /api/server/:id/roles/:id` - edit a role

### `member_roles`
+ `GET /api/servers/:id/members/:id/memberRoles` - returns roles for members
+ `DELETE /api/servers/:id/members/:id/memberRoles` - removes roles for members