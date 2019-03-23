# Sample State

    {
     entities: {
        videos: {
            1: {
              id: 1,
              description: "A boy meets a girl, they go on an adventure, and end up holding 
                            hands",
              creator: "James Cameron",
              rating: "PG-13",
              year: 2013,
              title: "Almost Famous",
              genreIds: [1,3,4],
            },
            2: {
              description: "The cat is soft, fuzzy and likes to break things",
              creator: "Little Johnny",
              rating: undefined,
              year: undefined,
              title: "Cute Cat",
              genreIds: [2],
            },
            3: {
              id: 3,
              description: undefined,
              creator: undefined,
              rating: "PG-13",
              year: 2018,
              title: "Location location LOCATION",
              genreIds: [],
            }
        },
        users: {
            11: {
              id: 11,
              email: "janesmith@gmail.com",
              likedVideoIds: [1,42,35], 
              myListVideoIds: [42],
              profileIds: [7, 6], 
            },
            25: {
              id: 25,
              email: "johnsmith@yahoo.com",
              likedVideoIds: [], 
              myListVideoIds: [],
              profileIds: [1],  
            }
        },
    },
    ui: {
        loading: true/false,
        loggedinModal: open/close
    },
    errors: {
        login: ["Incorrect username/password combination"],
        loggedin: ["You must be logged in the view this content"]
    },
    session: { currentUserId: 42 }
    }