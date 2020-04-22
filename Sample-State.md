
```javascript

{

    entities: {

        users: {
            1: {
                id: 1,
                username: 'blahblah@blah.com'
            }
            2: {
                id: 2,
                username: 'blahbla2h@blah2.com'
            }

        }

        channels: {
            1: {
                id: 1,
                ownerId : 2,
                totalViews: 9001,
                totalFollower: 100000,
                channelLogo: 'images/channelLogo2'
                live: true

            }
            2: {
                id: 2,
                ownerId : 1,
                totalViews: 9002,
                totalFollower: 100001,
                channelLogo: 'images/channelLogo1'
                live: false

            }


        }

        vods: {
            1: {
                id: 1,
                channelId: 1,
                title: 'Owning nubs',
                game: 'League of Legends',
                iconUrl: 'images/league.svg',
                views: 9001
            }
            2: {
                id: 2,
                channelId: 1,
                title: 'Owning nubs round 2',
                game: 'Overwatch',
                iconUrl: 'images/overwatch.svg',
                views: 99001
            }

        }


        follows: {
            1: {
                channelId: 1,
                userId: 2,
            }
            2: {
                channelId: 2,
                userId: 2,
            }
            3: {
                channelId: 3,
                userId: 2,
            }
        }

        streams: {
            1: {
                id: 1,
                channelId : 2,
                title: 'Not chill stream',
                category: 'gaming',
                game: 'Valorant',
                watching: '1231123'
            }

            2: {
                id: 2,
                channelId : 1,
                title: 'Chill stream',
                category: 'Just Chatting',
                game: 'Chat',
                watching: '13'
            }
        }


        chat_rooms: {

            1: {
                id: 1,
                channelId: 2,
                chatableId: 3,
                chatableType: vod 
            }

            
            2: {
                id: 2,
                channelId: 2,
                chatableId: 1,
                chatableType: stream 
            }


        }


        messages: {
            1: {
                id: 1,
                chatRoomId: 1,
                userId: 2,
                contents: 'Hi Walker'
            }

            2: { 
                id: 2,
                chatRoomId: 1,
                userId: 1,
                contents: 'I wonder if Walker will read this?'
            }

            3: { 
                id: 3,
                chatRoomId: 1,
                userId: 1,
                contents: 'idk'
            }
        }
      
    session: {
        currentUserId: 1
    }

    ui: {
        modal: false,
        darkMode: true
    }
    errors: {
        loginAttempt: ["Password is too long and complex. Please make a simpler one"]
    }


}   


```