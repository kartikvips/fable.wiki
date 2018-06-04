
      // NOTE: "fables" have been fetched for the user below, indicating
      // that his profile page has been visited.  Note also that his email address
      // has been fetched, indicating that he is the currentUser.`
{
  entities: {
    authors: {
      24: {
        id: 244,
        full_name: "Andres Alfaro",
        bio: "TA Life.",
        avatar_url: "http://www.dododo.com/aa.png",
        creation_date: "2018-05-27 10:2:54"
        },


      37: {
        id: 379,
        full_name: "Jackie Chan",
        bio: "An empty delight.",
        e-mail: "jackiedaman@boomboompow.com",
        avatar_url: "http://www.ninja.com/yupthatsme.png",
        creation_date: "2018-04-27 11:59:59",
        fables: [ 14, 34, 42 ],
        followees: [ 4, 8, 15 ]
        bookmarks: [ 16, 23, 42 ]
        }
      },
      
    fables: {
      19: {
        id: 19,
        title: "Power of the mephite",
        author_id: 379,
        featured_image_url: "http://www.dododo.com/mephite.png",
        publish_date: "2018-06-01 9:30:54",
        bits: [ 664, 229, 508, 379, 152 ],
        current_user_likes: false
        },
        
      23: {
        id: 23,
        title: "How nouns became verbs",
        author_id: 379,
        featured_image_url: "http://www.unsplash.com/fakeimage.png",
        publish_date: "2018-02-27 10:23:54",
        bits: [ 854, 298, 350, 737, 515 ],
        current_user_likes: false
        },

      54: {
        id: 54,
        title: "American Apocalypse: The Decline of US Steel",
        author_id: 379,
        featured_image_url: "http://www.unsplash.com/fakeimage.png",
        publish_date: "2018-02-27 10:23:54",
        bits: [ 28, 42, 50, 37, 55, 63, 29 ]
        current_user_likes: false
        }
      },

    bits: {
      41: {
        id: 41,
        text: "Text",
        bitable_id: 31949,
        content_type: "paragraph"
        ord: 1
        },
        
      32: {
        id: 32,
        url: "http://www.unsplash.com/fakeimage.png",
        chunkable_id: 23,
        content_type: "image"
        ord: 2
        },

      45: {
        id: 45,
        chunkable_id: 23,
        content_type: "divider"
        ord: 5
        }
      },

    comments: {
      319: {
        id: 319,
        author_id: 379,
        article_id: 19,
        publish_date: "2018-02-27 10:23:54",
        bits: [ 41, 21 ]
        current_user_likes: false
        },
        
      423: {
        id: 423,
        author_id: 379,
        parent_id: 319,
        article_id: 19,
        publish_date: "2018-02-27 10:23:54",
        bits: [ 61, 21 ]
        current_user_likes: false
        },

      64: {
        id: 64,
        author_id: 37,
        article_id: 19,
        publish_date: "2018-02-27 10:23:54",
        bits: [ 72 ]
        current_user_likes: false
        }
      }
    },

  ui: {},
  errors: {},
  session: {
    currentUser: {
      id: 37
      }
    }
}`