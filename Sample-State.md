Sample State

```javascript

{
  entities: {
    users: {
      1: {
        id: 4,
        first_name: "Patrick",
        last_name: "Mahomes",
        company_name: "Kansas City Chiefs",
        industryType: "Entertainment",
        state_date: "April 2017",
        end_date: "present",
        job_title: "Quarterback"
      },
      2: {
        id: 3,
        first_name: "Andy",
        last_name: "Reid",
        company_name: "Kansas City Chiefs",
        industryType: "Entertainment",
        state_date: "January 2013",
        end_date: "present",
        job_title: "Head Coach"      
      }
    },
    posts: {
      1: {
        id: 1,
        body: "Kansas City Chiefs have the best vertical threat in Tyreke Hill.",
        author_id: 2
      }
      2: {
        id: 4,
        body: "Tyrann Mathieu is the most versatile safety in the NFL.",
        author_id: 1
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
        user_id: 1,
        post_id: 1
      },
      2: {
        id: 2,
        user_id: 2,
        post_id: 2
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
      1: {industry_type: "Entertainment"},
      2: {industry_type: "Pharmacy"}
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