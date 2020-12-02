```js
{
  entities: {
    channels: {
        1: {
            id: 1,
            title: "general",
            description: "This channel is for team-wide communication and announcements. All team members are in this channel.",
            authorId: 11,
        },
        2: {
            id: 2,
            body: "rubber-ducky announcements",
            dedsciption: "This channel is for announcements regarding students and staff of the September 2020 cohort.",
            authorId: 25,
        },
        3: {
            id: 3,
            body: "help-requests",
            dedsciption: "For technical issues! Ask for help or aid in answering a question!",
            authorId: 11,
        }
    },

    direct_messages: {
        1: {
            id: 1,
            authorId: 11,
        },
        2: {
            id: 2,
            authorId: 25,
        },
        3: {
            id: 3,
            authorId: 11,
        }
    },

    users: {
        11: {
            id: 11,
            username: "YellowOrangutan",
            fullname: "Guest User"
        },
        25: {
            id: 25,
            username: "Matt",
            fullname: "Matt Yao"
        }
    },

    messages: {
        1: {
            id: 1,
            body: "Hello there",
            author_id: 11,
            channel_id: 2
        },
        2: {
            id: 1,
            body: "Ezekiel 25:17",
            author_id: 25,
            channel_id: 2
        },
        3: {
            id: 3,
            body: "How do we normalize state?",
            author_id: 25,
            direct_message: 1
        }
    },

    reactions: {
        1: {
            id: 1,
            reaction_type: "like",
            user_id: 25,
            message_id: 1
        },
        2: {
            id: 2,
            body: "fire",
            user_id: 11,
            message_id: 1
        } 
    }
  },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },

  session: { currentUserId: 25 }
}
```