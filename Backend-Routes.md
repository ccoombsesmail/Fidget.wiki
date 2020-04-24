## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `channels`
+ `GET /api/channels` - returns all channels for channel search feature (filtering based on user input using regex)
+ `GET /api/channels/:channel_id` - returns specific channel information
+ `POST /api/channels/` - create channel
+ `DELETE/api/channels/:channel_id` - delete channel

### `vods`

+ `GET /api/vods` - gets relevant vods (filter by channelId)
+ `GET /api/vods/:vod_id` - get specific vod
+ `POST /api/vods/` - upload vod
+ `DELETE/api/vods/:vod_id` - deletevod


### `follows`

+ `POST /api/follows` - follow a channel 
+ `DELETE /api/follows/:channel_id` - unfollow a channel

### `streams`
+ `GET /api/streams/` - get all streams to display in directory //note: streams is subject to change. Will be more clear 
                                                                //when implementing stream functionality
+ `GET /api/stream/:stream_id` - get specific stream
+ `POST /api/stream/` - instantiate a stream
+ `POST /api/stream/:stream_id` - delete a stream

### `chat_rooms`

+ `POST /api/chatroom/` - create a chat room for a vod or stream
+ `GET /api/chatroom/:chat_room_id` - get chat room details when viewing a video/stream
+ `DELETE /api/chatroom/:chat_room_id` - delete a chat room after ending stream

### `messages`

+ `GET /api/messages/` - get all messages filtered by chat_room_id and/or timestamp for vod chat playback
+ `POST /api/messages/` - create a message
+ `DELETE /api/messages/` - delete messages after a certain amount of time









