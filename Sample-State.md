```javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "kujo_jotaro",
        email: "starplatinum@gmail.com"
      },
      2: {
        id: 2,
        username: "hanma_baki",
        email: "strongestbeing@gmail.com"
      },
      3: {
        id: 3,
        username: "j_lawrence",
        email: "itadorisavior@gmail.com"
      }
    },
    servers: {
      4: {
        id: 4,
        server_name: "Stardust Crusaders",
        host_id: 1
      },
      5: {
        id: 5,
        server_name: "Morio Cho",
        host_id: 3,
        cohost_id: 2
      },
    },
    text_channels: {
      6: {
        id: 6,
        text_channel_name: "General",
        server_id: 4
      },
      7: {
        id: 7,
        text_channel_name: "League",
        server_id: 4
      },
      8: {
        id: 8,
        text_channel_name: "General",
        server_id: 5
      }
    },
    text_channel_messages: {
      9: {
        id: 9,
        author_id: 1,
        channel_id: 6,
        chat_content: "Yare Yare Daze",
        created_at: "04/16/2021"
      },
      10: {
        id: 10,
        author_id: 2,
        channel_id: 6,
        chat_content: "...",
        created_at: "04/16/2021"
      },
      11: {
        id: 11,
        author_id: 3,
        channel_id: 7,
        chat_content: "I'm a girl",
        created_at: "04/16/2021"
      }
    },
    direct_message_channels: {
      12: {
        id: 12,
        user1_id: 1,
        user2_id: 2
      }
    },
    direct_messages: {
      13: {
        id: 13,
        author_id: 1,
        channel_id: 12,
        chat_content: "Are you a Stand User?",
        created_at: "04/17/2021"
      },
      14: {
        id: 14,
        author_id: 2,
        channel_id: 12,
        chat_content: "No, what is that?",
        created_at: "04/18/2021"
      }
    },
    server_members: {
      15: {
        id: 15,
        server_id: 4,
        member_id: 1
      },
      16: {
        id: 16,
        server_id: 4,
        member_id: 2
      },
      17: {
        id: 17,
        server_id: 4,
        member_id: 3
      },
      18: {
        id: 18,
        server_id: 5,
        member_id: 2
      },
      19: {
        id: 19,
        server_id: 5,
        member_id: 3
      }
    },
    text_channel_users: {
      20: {
        id: 20,
        text_channel_id: 6,
        user_id: 1
      },
      21: {
        id: 21,
        text_channel_id: 6,
        user_id: 2
      },
      22: {
        id: 22,
        text_channel_id: 7,
        user_id: 3
      },
      23: {
        id: 23,
        text_channel_id: 7,
        user_id: 1
      },
      24: {
        id: 24,
        text_channel_id: 8,
        user_id: 3
      }
    }
  },

  session: { currentUserId: 1 },

  ui: {
    loading: true / false,
    modal: true / false,
    nightmode: true
  },

  errors: {
    userErrors: ["username taken"],
    sessionErrors: ["Incorrect username/password combination"]
  }
 
}

```