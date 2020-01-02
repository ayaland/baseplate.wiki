{
  entities: {
    todos: {
      1: {
        id: 1,
        name: "roof wrong color",
        body: "we need more red 2 x 8 slopes",
        ownerId: 11,
      },
      2: {
        id: 2,
        name: "Finish adding tree leaves",
        body: "There can never be too many!",
        ownerId: 11,
      },
     3: {
       id: 3,
       name: "swap narrow transparent neon canopy for full half-dome",
       body: "there can never be enough neon"
       ownerId: 11,
      },
    },
    users: {
      11: {
        id: 11,
        name: "Forestman2",
        bio: "V-necks >> collars",
        email: "wfeather@hideout.com",
        theme: :green,
        todos: [1, 3]        
      },
      25: {
        id: 25,
        name: "Blacktron",
        bio: "We are smiling and industrious.",
        email: "neon10@fgeneration.com",
        them: :black,
        todos: [2],
      }
    },
    messages: {
      10: {
        ownerId: 11,
        title: "Where is my brick separator?",
        body: "Seriously, who took it? It's the green one; they're rare.",
        subscribers: [11, 25]
      },
      11: {
        ownerId: 11,
        title: "I bought more road plates!",
        body: "T-intersection and 2 straight sections",
        subscribers: [11]
      },
      12: {
        ownerId: 25,
        title: "should more of the town be black brick?",
        body: "from an aesthetic viewpoint",
        subscribers: [25]
      },
    }
  },
  boosts: {
     21: {
      userId: 11,
      body: "",
      emoji: :green_apple: ,
      messageId: "12"
     },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    messageBoard: ["Message cannot be blank"],
  },
  session: { currentUserId: 25 }
}