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
    userMovies: [{
        id: 1,
        title: 'Boss Baby',
        description: 'A cartoon baby movie',
        rating: 'PG-13',
        content_length: '1:50'
      }],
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
        movieIds: [1]
      },
      2: {
        id: 2,
        name: 'Comedy',
        movieIds: [2]
      },
      3: {
        id: 3,
        name: 'Horror/Thriller',
        movieIds: []
      }
    }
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