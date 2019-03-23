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
        user: {
            42: {
              id: 42,
              email: "janesmith@gmail.com",
              profileIds: [7, 6], 
            }
        },
        profiles: {
            7: {
              id: 7,
              name: Jane,
              likesVideoIds: [7,2,3], 
              myListVideoIds: [84],
            },
            6: {
              id: 6,
              name: littleJane,
              likesVideoIds: [], 
              myListVideoIds: [14, 32, 13, 65],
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