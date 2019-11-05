```js
{
  entities: {
    messages: {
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
    },
    users: {
      1: {
            id: 1,
            username: "zombie_kid",
          },
      2: {
        id: 2,
        username: "guy_fieri",
      },
      3: {
        id: 3,
        username: "manny_pacquiao",
      }
    },
    channels: {
      1: {
        id: 1,
        channelName: "General",
      },
      2: {
        id: 2,
        channelName: "Foodies",
      },
      channelMemberships: {
        1: {
          id: 1,
          userId: 1,
          channelId: 1
        },
        2: {
          id: 2,
          userId: 1,
          channelId: 2
        },
        3: {
          id: 3,
          userId: 2,
          channelId: 1
        },
        4: {
          id: 4,
          userId: 3,
          channelId: 1
        },
      }
  },
  ui: {
    loading: true/false,
    activeChannel: "General"
  },
  errors: {
    signIn: ["Sorry, you entered an incorrect email address or password."]
  },
  session: { currentUserId: 1 }
}
```