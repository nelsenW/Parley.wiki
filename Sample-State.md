```js
{
  entities: {
    friends: {
      1: {
        id: 1,
        user_id: 1,
        friend_id: 2,
      }
    },
    users: {
      1: {
        id: 1,
        username: 'nelsenw',
        email: 'nelsenw@mail.com',
        birthday: '01/23/2000'
      },
      2: {
        id: 2, 
        username: 'justabot',
        email: 'demobot@mail.com',
        birthday: '01/01/2000'
      }
    },
    servers: {
        1: {
           id: 1, 
           owner_id: 1,
           name: 'baby plants'
        }
    },
    members: {
      1: {
        id: 1,
        server_id: 1,
        user_id: 1
      },
      2: {
        id: 2,
        server_id: 2,
        user_id: 2
      }
    },
    channels: {
      1: {
        id: 1,
        server_id: 1,
        type: 'text',
        name: 'gardnin'
      },
      2: {
        id: 2,
        server_id: 1,
        type: 'voice',
        name: 'talk to the plants'
      }
    },
    roles: {
      1: {
        id: 1,
        name: 'plant master',
        color: 'mauve',
        server_id: 1
      }
    },
    messages: {
      1: {
        id: 1,
        text: 'let''s grow some plants',
        user_id: 1,
        messagable_id: 1,
        messagable_type: 'channel'
      },
      2: {
        id: 2,
        text: 'I am not your friend I am a bot',
        user_id: 2,
        messagable_id: 2,
        messagable_type: 'dm'
      }
    },
    member_roles:{
      1: {
        id: 1,
        role_id: 1,
        member_id: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```