```javascript
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "cool movie 4",
                description: "its a cool movie",
                contentRating: "PG",
                year: 1999,
                extras: [1],
                trailers: [1]
            }
        },
        trailers: {
            1: {
                id: 1,
                title: "watch me eat this watermelon",
                description: "well now i have cramps",
                movieId: 1
            }
        },
        extras: {
            1: {
                id: 1,
                title: "hes eating a watermelon",
                description: "uhh he doesnt look too good",
                extrableId: 1,
                extrableType: "movie"
            }
        },
        network: {
            1: {
                id: 1,
                name: "homie shop tv"
            }
        },
        series: {
            1: {
                id: 1,
                title: "homie guy",
                description: "who doesnt want to hang with their homies?",
                contentRating: "TVXQ",
                networkId: 1,
                year: 1420,
                episodes: [1],
                extras: []
            }
        },
        episodes: {
            1: {
                id: 1,
                title: "homies in the streets",
                description: "homies in yo house",
                length: 420,
                seasonNumber: 1,
                episodeNumber: 1,
                seriesId: 1
            }
        },
        watchlist: {
            1: {
                id: 1,
                userId: 1,
                listableId: 1,
                listableType: "series"
            }   
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 1}
}
```