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
    myLists: {
      1: {
        userId: 1,
        movieId: 1
      },
      2: {
        userId: 1,
        movieId: 2
      }
    },
    movies: {
      1: {
        id: 1,
        title: 'Boss Baby',
        description: 'A cartoon baby movie',
        rating: 'PG-13',
        content_length: '1:50'
      },
      2: {
        id: 2,
        title: 'White Chicks',
        description: 'Undercovers detective find themselves on the cusp of solving some mystery',
        rating: 'PG',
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