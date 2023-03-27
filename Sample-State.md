```js
{
   entities: {
      users: {
         1: {
            id: 1,
            username: "shank35",
            email: "shan@gmail.com",
         },
         2: {
            id: 2,
            username: "noahk35",
            email: "noah@gmail.com",
         },
         3: {
            id: 3,
            username: "timk35",
            email: "tim@gmail.com",
         },
      },
      videos: {
         1: {
            id: 1,
            title: "my TubeYou channel",
            body: "this is my new TubeYou channel. please subscribe",
            uploaderId: 1,
            videoUrl: "<url>",
            likerIds: [1]
            dislikerIds: [2, 3],
            commentIds: [1, 2, 3],

         },
      },
      comments: {
         1: {
            id: 1,
            content: "this video is funny",
            videoId: 1,
            authorId: 2,
            likerIds: [1, 2],
            dislikerIds: [],
          },
          2: {
            id: 2,
            content: "i subscribed",
            videoId: 1,
            authorId: 1,
            likerIds: [1, 2],
            dislikerIds: [],
          },
          3: {
            id: 3,
            content: "haha",
            videoId: 1,
            authorId: 2,
            likerIds: [2, 3],
            dislikerIds: [1],
          },
      },
   },
   ui: {
      loading: true/false,
      modal: true/false,
   },
   errors: {
      session: ["Incorrect username/password combination"],
      video: [],
   },
   session: { currentUserId: 1 }
}
```