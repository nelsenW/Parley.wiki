# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns relevant servers
+ `GET /api/server/:id` - returns server
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - edit a server
+ `DELETE /api/servers/:id` - destroy a server
