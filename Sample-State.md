


{
    entities: {
        users: {
            1: {
                id: 1
                username: 'Cool Dude',
                email: 'cool@dude.com',
                soundIds: [1],
                commentIds: [2],
            },
            
            2: {
                id: 2
                username: 'Nick Hexum',
                email: 'nick@311.com',
                soundIds: [2],
                commentIds: [1]
            },
            
            3: {
                id: 3
                username: 'Mr. Bojangles',
                email: 'dance@bojangles.com',
                soundIds: [3],
                commentIds: [3]
            
            },
        
            4: {
                id: 4
                username: 'Lil Rollie',
                email: 'RIP@imissyou.com',
                soundIds: [4],
                commentIds: []
            },
    
        }

        sounds: {
            1: {
                id: 1,
                title: 'Teen Dreamin',
                tag: '#Dream Pop',
                description: 'single from "Mammoth Life" self-titled album'
            },
            
            2: {
                id: 2,
                title: 'Boots & Legs',
                tag: '#podcast',
                description: 'a podcast dedicated to foot coverings and the things that go in them'
            },

            3: {
                id: 3,
                title: 'Old Man Yells',
                tag: '#ambient',
                description: 'Bootleg recording of my neigbhor yelling at kids running across his lawn'
            },

        }

        comments: {
            1: {
                id: 1,
                author_id: 2,
                sound_id: 1,
                body: "This is the greatest song I've ever heard!!"
            },

            2: {
                id: 2,
                author_id: 1,
                sound_id: 2,
                body: "Boots & Legs inspired me to wear socks."
            },

            3: {
                id: 3,
                author_id: 3,
                sound_id: 3,
                body: "Do we live on the same block?"
            }
        }

        


    }
}