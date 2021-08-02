Sample State

```javascript

{
  entities: {
    users: {
      1: {
        id: 4,
        firstName: "Patrick",
        lastName: "Mahomes",
        companyName: "Kansas City Chiefs",
        industryType: "Entertainment",
        stateDate: "April 2017",
        endDate: "present",
        jobTitle: "Quarterback"
      },
      2: {
        id: 3,
        firstName: "Andy",
        lastName: "Reid",
        companyName: "Kansas City Chiefs",
        industryType: "Entertainment",
        stateDate: "January 2013",
        endDate: "present",
        jobTitle: "Head Coach"      
      }
    },
    posts: {
      1: {
        id: 1,
        body: "Kansas City Chiefs have the best vertical threat in Tyreke Hill.",
        authorId: 2
      }
      2: {
        id: 4,
        body: "Tyrann Mathieu is the most versatile safety in the NFL.",
        authorId: 1
      }
        comments: {
          id: 1,
          postId: 7,
          commentAuthorId: 8,
          postAuthorId: 9,
          body: "I agree, the honey badger is the best safety in the NFL"
        },
        comments: {
          id: 2,
          postId: 4,
          commentAuthorId: 3,
          postAuthorId: 2,
          body: "Tyreke has one of the best 9 routes ever!"
        }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        postId: 1
      },
      2: {
        id: 2,
        userId: 2,
        postId: 2
      }
    },
    companies: {
      27: {
        companyName: "Kansas City Chiefs",
        size: 53,
        industryType: "Entertainment",
        location: "Kansas City"
      },
      38: {
        companyName: "Centene",
        size: 15000,
        industryType: "Pharmacy",
        location: "St. Louis"
      }
    },
    indsustries: {
      1: {industryType: "Entertainment"},
      2: {industryType: "Pharmacy"}
    },
    connections: {
      1: {
        userId: 17,
        connectedUser: 15
      },
      2: {
        userId: 15,
        connectedUser: 17
      }
    },
    industries: {
      1: { industryType: "Entertainment" },
      2: { industryType: "Pharmacy"}
    },
  },
  errors: {
    login: ["Incorrect username/Password incorrect"],
    postForm: ["Post body cannot be blank"]
  },
  session: { currentuserId: 27 }
}