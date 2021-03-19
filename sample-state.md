```
entities: {
    decks: {
      1: {
        id: 1,
        objective: "Learn how to use React",
        title: "React",
        authorId: 4
      },
      2: {
        id: 2,
        objective: "Learn how to use Redux",
        title: "Redux",
        authorId: 9
      }
    },
    tags: {
      1: {
        id: 1,
        name: "React"
      },
      2: {
        id: 2,
        name: "Redux"
      }
    },
    cards: {
      26: {
        id: 26,
        deck_id: 1
        title: "What is the purpose of the virtual DOM?",
        body: "To increase performance by reducing changes to the real DOM"
      },
      31: {
        id: 31,
        deck_id: 1
        title: "What company created React?",
        body: "Facebook"
      },
      42: {
        id: 42,
        deck_id: 2
        title: "What does Redux help with?",
        body: "Managing the store of an application"
      }
    },
    users: {
      4: {
        id: 4,
        email: "codeflayer33@yahoo.com"       
      },
      9: {
        id: 9,
        email: "reactwarrior96@gmail.com"
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
    loginModalVisible: true/false,
    signupModalVisible: true/false

  },
  errors: {
    login: ["Your email or password is incorrect"],
    deckForm: ["Deck name cannot be empty"],
    cardForm: ["Front of card cannot be empty"]
  },
  session: { currentUserId: 4 }
}
```