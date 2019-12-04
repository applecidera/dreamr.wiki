```js
{
  entities: {
    dreams: {
      5: {
        id: 5,
          body: "look at my kewl shiny thing",
          content_url: "https://kewl_shiny_thing.gif",
          dreamer_id: 2,
      },
      4: {
        id: 4,
          body: "lvl 99 in the new pokemon already",
          content_url: "https://lvl99snorlax.png",
          dreamer_id: 1,
      },
      3: {
        id: 3,
          body: "only old people will understand",
          content_url: "https://better_music_url.mp3",
          original_dream_id: 2,
          dreamer_id: 3,
      },
      2: {
        id: 2,
          body: "music was so much better back in the day",
          content_url: "https://better_music_url.mp3",
          dreamer_id: 2,
      },
      1: {
        id: 1,
          body: "procrastination_nation",
          content_url: "https://motivational_procrastination_poster.gif",
          dreamer_id: 1,
      },
    },
    dreamers: {
      1: {
        id: 1,
        username: "manwithacan",
        profile_picture: "https://can_of_chicken_noodle_soup.png",
        dreamed: [1,4],
      },
      2: {
        id: 2,
        username: "manwithaplan",
        profile_picture: "https://can_of_chicken_noodle_soup.png",
        dreamed: [2, 5],
      },
      3: {
        id: 3,
        username: "13375up0r|-|4x0r",
        profile_picture: "https://generic_anime_picture.gif",
        dreamed: [3],
      },
    },
    insights: {
      1: {
        id: 1,
        body: "mood",
        dream_id: 1,
        dreamer_id: 2,
      },
      2: {
        id: 2,
        body: "ok boomer",
        dream_id: 3,
        dreamer_id: 2,
      },
      3: {
        id: 3,
        body: "finna buy shield",
        dream_id: 4,
        dreamer_id: 1,
      },
    },
    aspirations: {
      5: {
        dream_id: 1,
        dreamer_id: 3,
      },
      6: {
        dream_id: 2,
        dreamer_id: 1,
      },
      7: {
        dream_id: 3,
        dreamer_id: 1,
      },
    },
    daydreamers: {
      26: {
        dreamer_id: 3,
        follower_id: 2,
      },
      27: {
        dreamer_id: 3,
        follower_id: 2,
      },
      28: {
        dreamer_id: 2,
        follower_id: 3,
      },
    },
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect login credentials"],
    dreams: ["Dreams must contain content"],
    insights: ["You already provided insight"],
  },
  session: { currentUserId: 4 }  
}
```