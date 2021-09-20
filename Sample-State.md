``` 
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "test1".
        email: "test1@email.com"
      },
      2: {
        id: 2,
        name: "test2".
        email: "test2@email.com"
      },
      3: {
        id: 3,
        name: "test3".
        email: "test3@email.com"
      },
      4: {
        id: 4,
        name: "test4".
        email: "test4@email.com"
      },
    },
    servers: {
      1: {
          id: 1,
          name: "server1".
          ownerId: 3 
      },
      2: {
          id: 2,
          name: "server2".
          ownerId: 2
      },
      3: {
          id: 3,
          name: "server3".
          ownerId: 1
      },
    },
    channels: {
      1: {
          id: 1,
          name: "channel1",
          serverId: 3
      },
      2: {
          id: 2,
          name: "channel2",
          serverId: 2
      },
      3: {
          id: 3,
          name: "channel3",
          serverId: 1
      },
    },
    messages: {
      1: {
          id: 1,
          body: "Howdy!",
          userId: 4,
          channelId: 2,
          serverId: 1,
          createdAt: 2021-09-19 00:00:00,
          editedAt: 2021-09-19 00:00:00
       },
       2: {
          id: 2,
          body: "Gig'em!",
          userId: 3,
          channelId: 2,
          serverId: 1,
          createdAt: 2021-09-19 00:00:01,
          editedAt: 2021-09-19 00:00:01
       },
       3: {
          id: 3,
          body: "Hook'em!",
          userId: 2,
          channelId: 2,
          serverId: 1,
          createdAt: 2021-09-19 00:00:10,
          editedAt: 2021-09-19 00:00:10
       },
    },
    userServers: {
      1: {
        id: 1,
        userId: 2,
        serverId: 2
      },
      2: {
        id: 2,
        userId: 1,
        serverId: 1
      },
      3: {
        id: 3,
        userId: 3,
        serverId: 3
      },
    },
    ui: {
     loading: false,
     modal: 'Sign up',
     modal: 'Sign in
    },
    session: {
      currentUserId: 1
    },
    errors: {
      signIn: ['Invalid Email', 'Invalid Password'],
      signUp: ['Email taken', 'Invalid Username', 'Invalid Password']
    }
  }
  

}
