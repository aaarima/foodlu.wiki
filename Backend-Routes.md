# Backend Routes

Restful routes for the backend.

# HTML
## main page
#### `GET /`
returns html for static page

# API Endpoints
## users
#### `GET /api/users`
- returns user info

#### `POST /api/users`
- signup

## session
#### `POST /api/session`
- create new session

#### `DELETE /api/session`
- logout

## series
#### `GET /api/series`
- Index for series (TV series)
    - series name, description only

#### `GET /api/series/:id`
- Returns Detailed Series Info
    - returns all info for selected series

## genres
#### `GET /api/genres`
- Index for genres
    - genre name, genre description only

#### `GET /api/genres/:id`
- Show for genres
    - contains `series`/`movies` within genre

## episode
#### `GET /api/episode/:id`
- Returns detailed info for episode.

## movies
#### `GET /api/movies`
- Movies index

#### `GET /api/movies/:id`
- Returns detailed info for movie

## mystuff
#### `GET /api/mystuff`
- mystuff (watchlist) index
- returns array of episodes and minor episode info for all returned episodes

#### 

