```js
{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "Blue Moon over Sea",
        photoFileUrl: "/somehash1/blue-moon-over-sea.jpg"
        description: "Near Astoria Park",
        privacy: 1,
        location: "New York",
        category: 5,
        authorId: 23,
        tags: [2,3,4],
        comments: [1]
      },
      2: {
        id: 2,
        title: "Miracle in Desert",
        photoFileUrl: "/somehash2/miracle-in-desert.jpg"
        description: "Great Pyramids",
        privacy: 1,
        location: "Egypt",
        category: 5,
        authorId: 34,
        tags: [1,3],
        comments: [2,3]
      }
    },
    users: {
      3: {
        id: 3,
        username: "SYlgr",
        postedPhoto: [],
        authoredComments: [1]
      },
      23: {
        id: 23,
        username: "zbmike",
        postedPhoto: [1],
        authoredComments: [2]
      },
      34: {
        id: 34,
        username: "christyyn",
        postedPhoto: [2],
        comments: [3]
      }
    },
    photoLikes: {
      1: {
        likerId: 23,
        photoId: 2
      },
      2: {
        likerId: 34,
        photoId: 1
      }
    },
    follows: {
      1: {
        userId: 23,
        followerId: 34
      },
      2: {
        userId: 34,
        followerId: 23
      }
    },
    tags: {
      1: {
        tag: "desert"
      },
      2: {
        tag: "night"
      },
      3: {
        tag: "clear sky"
      },
      4: {
        tag: "sea"
      }
    },
    galleries: {
      1: {
        title: "travel",
        photos: [1,2]
      }
    },
    comments: {
      1: {
        body: "so tranquil...",
        photoId: 1,
        commenterId: 3,
        parentCommentId: null
      },
      2: {
        body: "Nice photo! Such a great view."
        photoId: 2,
        commenterId: 23,
        parentCommentId: null
      },
      3: {
        body: "Thank you for your comment!"
        photoId: 2,
        commenterId: 34,
        parentCommentId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Wrong username/password combination"],
    photoUploadForm: ["Upload failed"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 23 }
} 
```