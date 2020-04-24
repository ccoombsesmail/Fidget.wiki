## Frontend Routes
Component Tree:
+ `Root`
  + `App`
    + `NavBar`
         + `SearchBarComponent`
         + `GreetingComponent`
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

+ `/directory`
     + `CatagoriesIndexComponent`
          + `CatagoryItemComponent`
 + `/directory/livechannels`
     + `LiveChannelsComponent`
          + `ChannelItemComponent`


+ `/directory/game/:game_name/livechannels`
   + `LiveChannelsComponent`
          + `ChannelItemComponent`

+ `/directory/game/:game_name/videos/all`
   + `VideoIndexComponent`
          + `VideoItemComponent`
