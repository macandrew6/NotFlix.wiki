```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'noodles@gmail.com'
      },
      2: {
        id: 2,
        email: 'khalesi@got.com'
      }
    },
    // potential profile data <= must talk to mike
    lists: {
      1: {
        id: 1,
        name: 'Notflix Originals'
      },
      2: {
        id: 2,
        name: 'New Releases'
      },
      3: {
        id: 3,
        name: 'Trending Now'
      },
      4: {
        id: 4,
        name: 'Comedies'
      }
    },
    movies: {
      1: {
        id: 1,
        title: 'Boss Baby',
        description: 'A cartoon baby movie',
        rating: 'PG-13',
        img_url: 's3awsorrailscontentcontainerserver.com',
        video_url: 's3awsorrailscontentcontainerserver.com',
        trailer_url: 's3awsorrailscontentcontainerserver.com',
        content_length: '1:50'
      },
      2: {
        id: 2,
        title: 'White Chicks',
        description: 'Undercovers detective find themselves on the cusp of solving some mystery',
        rating: 'PG',
        img_url: 's3awsorrailscontentcontainerserver.com',
        video_url: 's3awsorrailscontentcontainerserver.com',
        trailer_url: 's3awsorrailscontentcontainerserver.com',
        content_length: '1:50'
      }
    },
    genres: {
      1: {
        id: 1,
          name: 'Animation',
      },
      2: {
        id: 2,
          name: 'Comedy'
      },
      3: {
        id: 3,
          name: 'Horror/Thriller'
      }
    }
    movies_lists: {
      1: {
        movie_id: 1,
        list_id: 3
      },
      2: {
        movie_id: 2,
        list_id: 4
      }
    },
    movies_genres: {
      1: {
        movie_id: 1,
        genre_id: 1
      },
      2: {
        movie_id: 1,
        genre_id: 2
      },
      3: {
        movie_id: 2,
        genre_id: 2
      }
    }
  },
  ui: {
    modalOpen: false
  },
  errors: {
    session: ["Invalid email or password"]
  },
  session: {
    currentUser: {
      id: 2,
      email: "khalesi@email.com"
    }
  }
}