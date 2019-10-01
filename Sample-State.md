{



    entities: {
        videos: {
            1: {
                id: 1,
                url: "vid.url",
                title: "waka waka"
                body: "this is a test vid"
                user_id: 1
            }
            2: {
                id: 2,
                url: "vid.urltwo",
                title: "roll some dice"
                body: "this is a test vid but good"
                user_id: 2
            }
            3: {
                id: 3,
                url: "vid.urlthree",
                title: "clickbait"
                body: "this is a test vid youll hate"
                user_id: 3
            }
        },
        user: {
            1: {
                id: 1,
                username: "postems_magoo",
                content_arr: [vid_id: 1, comment_id: 1]
            }
            2: {
                id: 2,
                username: "mcmeme",
                content_arr: [vid_id: 2, comment_id: 2]

            }
            3: {
                id: 3,
                username: "tomathan_t_lionette",
                content_arr: [vid_id: 3, comment_id: 3]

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

       }
    }
}