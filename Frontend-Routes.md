## Frontend Routes
Component Tree:
+ `Root`
  + `App`
    + `NavBar`
    + `SideBar`
    + (main component goes here)


Routes: 

+ `/`
  + `LiveStreams`
  + `Catagories`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SignUpForm`
+ `/settings/profile`
  + `ProfileComponent`

+ `/:channelName`
    + `ChannelNavComponent`

    + `ChannelComponent`
        + `VideoPlayerComponent`
        + `ChannelDetailsComponent`
        + `ChatRoomComponent`
            + `MessageFormComponent`
            + `MessageComponent`

+ `/:channelName/videos`
    + `ChannelNavComponent`
    + `VideosIndexComponent`
        + `ChatRoomComponent`
            + `MessageFormComponent`
            + `MessageComponent`

+ `/:channelName/videos/:videoId`
    + `ChannelNavComponent`
    + `VideoPlayerComponent`
    + `ChatRoomComponent`
        + `MessageFormComponent`
        + `MessageComponent`
