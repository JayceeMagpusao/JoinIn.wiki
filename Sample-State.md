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
        state_date: "April 2017",
        end_date: "present",
        job_title: "Quarterback"
      },
      2: {
        id: 3,
        first_name: "Andy",
        last_name: "Reid",
        company_name: "Kansas City Chiefs",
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
    }
  }

}