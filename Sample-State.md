{



    entities: {
        videos: {
            1: {
                id: 1,
                url: "vid.url",
                body: "this is a test vid"
                user_id: 1
            }
            2: {
                id: 2,
                url: "vid.urltwo",
                body: "this is a test vid but good"
                user_id: 2
            }
            3: {
                id: 3,
                url: "vid.urlthree",
                body: "this is a test vid youll hate"
                user_id: 3
            }
        },
        user: {
            1: {
                id: 1,
                username: "postems_magoo",
                vid_id: 1,
                comment_id: 1
            }
            2: {
                id: 2,
                username: "mcmeme",
                vid_id: 2,
                comment_id: 2
            }
            3: {
                id: 3,
                username: "tomathan_t_lionette",
                vid_id: 3,
                comment_id: 3
            }
    

        },
        comment: {
            1: {
                id: 1,
                body: "this was ok"
            }
            2: {
                id: 2,
                body: "this was good"
            }
            3: {
                id: 1,
                body: "oh man"
            }

        },
        likes: {
            1: {
                user_id: 1,
                comment_id: 1,
            }
            2: {
                user_id: 2,
                comment_id: 2,
            }
            3: {
                user_id: 3,
                comment_id: 3,
            }

        },
    }
}