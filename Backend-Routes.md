# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `channels`
+ `GET /api/channels` - returns all channels
+ `GET /api/channels/:id` - gets channel by id
+ `POST /api/channels` - creates a channel
+ `DELETE /api/channels/:id` - remove a channe