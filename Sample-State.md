```javascript
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "cool movie 4",
                description: "its a cool movie",
                content_rating: "PG",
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
                movie_id: 1
            }
        },
        extras: {
            1: {
                id: 1,
                title: "hes eating a watermelon",
                description: "uhh he doesnt look too good",
                extrable_id: 1,
                extrable_type: "movie"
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
                content_rating: "TVXQ",
                network_id: 1,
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
                season_number: 1,
                episode_number: 1,
                series_id: 1
            }
        },
        watchlist: {
            1: {
                id: 1,
                user_id: 1,
                listable_id: 1,
                listable_type: "series"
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