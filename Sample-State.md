
```javascript

{

    entities: {

        users: {
            1: {
                id: 1,
                username: 'Xx720NoScoperxX'
            }
            2: {
                id: 2,
                username: 'user9000'
            }

        }

        channels: {
            1: {
                id: 1,
                ownerId : 2,
                totalViews: 9001,
                totalFollower: 100000,
                channelLogo: 'images/channelLogo2',
                live: true

            }
            2: {
                id: 2,
                ownerId : 1,
                totalViews: 9002,
                totalFollower: 100001,
                channelLogo: 'images/channelLogo1',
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
                chatableType: vod,
                messages: [32, 33, 45, 50],
                userIds: [1, 23, 2,4,5]

            }

            
            2: {
                id: 2,
                channelId: 2,
                chatableId: 1,
                chatableType: stream 
                messagesIds: [99, 103, 107, 113],
                usersIDs: [1,3,4,7]

            }


        }


        messages: {
            1: {
                id: 1,
                chatRoomId: 1,
                userId: 2,
                username: 'Charles'
                contents: 'Hi Walker',
                timeStamp: '11:23:12'
            }

            2: { 
                id: 2,
                chatRoomId: 1,
                userId: 1,
                username: 'Charles'
                contents: 'I wonder if Walker will read this?'
                timeStamp: '11:23:14'
            }

            3: { 
                id: 3,
                chatRoomId: 1,
                userId: 1,
                username: 'Charles'
                contents: 'idk, I'm talking to myself'
                timeStamp: '12:23:12'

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