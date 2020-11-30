{
{
  entities: {

   posts: {
      1: {
        id: 1,
        body: "omg the end of the Mayan calendar is coming! this is so spooky lol",
        authorId: 21
      },
      2: {
        id: 2,
        body: "this show on HBO came out last year and it is totally slept on imo. I think it's called "Game of Thrones"?",
        authorId: 21
      },
      3: {
        id: 3,
        body: "#YOLO",
        authorId: 43
      }
      4: {
        id: 4,
        body: "Yo Ben! I'm coming today right? CoD zombies ftw lol.",
        authorId: 21
        otherUserId: 43
      },
    },

  comments: {
    1: {
      id: 1,
      body: "Nah man I'm gonna watch the olympics..",
      postId: 4
      author_id: 21
    },
    2: {
      id: 2,
      body: That song is overrated ¯\_(ツ)_/¯,
      postId: 3
      author_id: 21
    }
  },

    users: {
      21: {
        id: 21,
        fullName: "Tristan Morgan",
        email: XXxxTrayMorgzxxXX@hotmail.com,
        basic_bio: "age - 15, education - Carterdale High, relationship status: single",
        written_bio: "my best friend is Ben :)"
      },
      43: {
        id: 43,
        fullName: "Ben Stacey",
        email: BenStace@gmail.com,
        basic_bio: "age - 14, education - Carterdale High, relationship status: in a relationship",
        written_bio: "always down to make new friends",
      }
    },

  },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect email/password combination"],
    postForm: ["Post body cannot be blank"],
  },

  session: { currentUserId: 21 }

}