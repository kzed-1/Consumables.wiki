```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "orange1",
        email: "orange1@email.com"        
      },
      2: {
        id: 2,
        username: "apple1",
        email: "apple1.email.com",
      }
    },

    recipes: {
      1: {
        id: 1,
        author_id: 1,
        title: "orange sorbet",
        body: "...",
        supplies: "..."

      },
      2: {
        id: 2,
        author_id: 2,
        title: "apple pie",
        body: "...",
        supplies: "..."
      },

    },

    steps: {
      1: {
        recipe_id: 2,
        title: "cut apples",
        body: "...",
      },
      2: { 
        recipe_id: 2,
        title: "make crust",
        body: "...",
      },
      3: {
        recipe_id: 2,
        title: "fill pie",
        body: "...",
      },
      8: {
        recipe_id: 1,
        title: "put sorbet in freezer",
        body: "...",
        image_url: "...",
      },
    },

    comments: {
      1: {
        recipe_id: 2,
        user_id: 1,
        body: "great recipe",
      },
      2: {
        recipe_id: 1,
        user_id: 2,
        body: "i love oranges",
      }
    },

    images: {
      1: {
        step_id: 2,
        user_id: 1,
        image_url: "./...",
      },

      2: {
        step_id: 1,
        user_id: 2,
        image_url: "./...",
    }
    },
     
    videos: {
      7: {
        step_id: 3,
        video_url: "./...",
      },
      9: {
        step_id: 10,
        video_url: "./...",
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    recipesForm: ["Title cannot be blank"],
    publishForm: ["Must have at least 1 image", "Must have title", "Must have body"]

  },
  session: { currentUserId: 1 }
}
