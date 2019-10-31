```js
{
  entities: {
    messages: {
      byId: {
        1: {
          id: 1,
          body: "i like turtles",
          senderId: 2,
          channelId: 1
        },
        2: {
          id: 2,
          body: "give me waffles",
          senderId: 3,
          channelId: 1
        },
        3: {
          id: 3,
          body: "no waffles for you!",
          senderId: 1,
          channelId: 1
        }
      }
    },
    users: {
      byId: {
        1: {
              id: 1,
              username: "zombie_kid",
              joinedChannelIds: [1, 2]        
            },
        2: {
          id: 2,
          username: "guy_fieri",
          joinedChannelIds: [1]
        },
        3: {
          id: 3,
          username: "manny_pacquiao",
          authoredChirpIds: [1]
        }
      },
      allIds: [1, 2, 3] 
    },
    channels: {
      byId: {
        1: {
          id: 1,
          channelName: "General",
          memberIds: [1, 2, 3]
        },
        2: {
          id: 2,
          channelName: "Foodies",
          memberIds: [1]
        }
      },
      allIds: [1, 2]
  },
  ui: {
    loading: true/false
  },
  errors: {
    signIn: ["Sorry, you entered an incorrect email address or password."],
  },
  session: { currentUserId: 1 }
}
```