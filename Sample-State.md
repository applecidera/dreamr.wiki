```js
{
  entities: {
    posts: {
      5: {
        id: 5,
        body: "look at my kewl shiny thing",
        content_url: "https://kewl_shiny_thing.gif",
        user_id: 4,
        total_likes: 3,
      },
      4: {
        id: 4,
        body: "lvl 99 in the new pokemon already",
        content_url: "https://lvl99snorlax.png",
        user_id: 1,
        total_likes: 2,
      },
      3: {
        id: 3,
        body: "only old people will understand",
        content_url: "https://better_music_url.mp3",
        original_post_id: 2,
        user_id: 3,
        total_likes: 0,
      },
      2: {
        id: 2,
        body: "music was so much better back in the day",
        content_url: "https://better_music_url.mp3",
        user_id: 2,
        total_likes: 4,
      },
      1: {
        id: 1,
        body: "procrastination_nation",
        content_url: "https://motivational_procrastination_poster.gif",
        user_id: 1,
        total_likes: 3,
      },
    },
    users: {
      1: {
        id: 1,
        username: "manwithacan",
        profile_picture: "https://can_of_chicken_noodle_soup.png",
        posted: [1,4],
      },
      2: {
        id: 2,
        username: "manwithaplan",
        profile_picture: "https://can_of_chicken_noodle_soup.png",
        posted: [2, 5],
      },
      3: {
        id: 3,
        username: "13375up0r|-|4x0r",
        profile_picture: "https://generic_anime_picture.gif",
        posted: [3],
      },
    },
    replies: {
      1: {
        id: 1,
        body: "mood",
        post_id: 1,
        user_id: 2,
      },
      2: {
        id: 2,
        body: "ok boomer",
        post_id: 3,
        user_id: 2,
      },
      3: {
        id: 3,
        body: "finna buy shield",
        post_id: 4,
        user_id: 1,
      },
    },
    likes: {
      1: {
        post_id: 1,
        user_id: 3,
      },
      2: {
        post_id: 2,
        user_id: 1,
      },
      3: {
        post_id: 3,
        user_id: 1,
      },
    },
    users_follows: {
      1: {
        user_id: 3,
        follower_id: 4,
      },
      2: {
        user_id: 2,
        follower_id: 4,
      },
      3: {
        user_id: 1,
        follower_id: 4,
      },
    },
    users_likes: {
      1: {
        user_id: 4,
        post_id: 1,
      },
      2: {
        user_id: 4,
        post_id: 4,
      },
      3: {
        user_id: 4,
        post_id: 5,
      },
    },
    users_posts: {
      1: {
        user_id: 4,
        post_id: 5,
      },
    },
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect login credentials"],
    posts: ["posts must contain content"],
    replies: ["You already provided insight"],
  },
  session: { currentUserId: 4 }  
}
```