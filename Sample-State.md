
``` javascript
{
    entities: {
        users: {
            3: {
                id: 3,
                name: 'John',
                email: 'John@john.com'
            },
            17: {
                id: 17,
                name: 'Jane',
                email: 'Jane@jane.com'
            },
            27: {
                id: 27,
                name: 'George',
                email: 'George@george.com'
            }
        },

        artists: {
            1:{
                id: 1,
                name: 'SZA'
            },
            2:{
                id: 2,
                name: 'Giveon'
            },
            3:{
                id: 3,
                name: 'NIKI'
            }
        },

        albums: {
            1:{
                id: 1,
                name: 'SOS',
                artistId: 1
            },
            2:{
                id: 2,
                name: 'Give Or Take',
                artistId: 2
            },
            3:{
                id: 3,
                name: 'Nicole',
                artistId: 3
            }
        },

        songs: {
            1:{
                id: 1,
                title: 'Snooze',
                albumId: 1
            },
            2:{
                id: 2,
                title: 'Lost Me',
                albumId: 2
            },
            3:{
                id: 3,
                title: 'Oceans and Engines',
                albumId: 3
            }
        },

        playlists: {
            1: {
                id: 1,
                name: 'playlist 1',
                ownerId: 1
            },
            2: {
                id: 2,
                name: 'playlist 2',
                ownerId: 2
            },
            3: {
                id: 3,
                name: 'playlist 3',
                ownerId: 3
            }
        },

        playlistTracks: {
            1: {
                id: 1,
                playlistId: 1,
                songId: 1
            },
            2: {
                id: 2,
                playlistId: 2,
                songId: 2
            },
            3: {
                id: 3,
                playlistId: 3,
                songId: 3
            }
        },

    },

    ui: {
        loading: true/false,
        modal: true/false
    },

    errors: {
        login: ['Incorrect email or password']
    },

    session: { currentUserId: 17}
}
```