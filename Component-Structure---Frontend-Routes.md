## Frontend Components
***
* Root
  * App
    * Splash
      * SignUp --> avatar selection page
      * SignIn
        * Browse
          * Navbar
          * MyList
          * Home
          * GenreLists

## Frontend Routes
***

  *  Route exact path=`"/"` => component={**Splash**}
  *  AuthRoute path=`"/signup"` => component={**SignupContainer**}
  *  AuthRoute path=`"/login"` => component={**LoginContainer**}
  *  ProtectedRoute path=`"/browse"` => component={**NavBarContainer**}
  *  ProtectedRoute path=`"/browse/search/:searchParams"` => component={**SearchBarContainer**}
     * GenresIndexItem
     * MoviesIndexItem
  *  ProtectedRoute path=`"/browse"` => component={**GenresIndexContainer**}
     * GenresIndex
     * ProtectedRoute path=`"/browse/genres/:genreId"` => component={**GenresShowContainer**}
       * GenresIndexItem
       * MoviesIndexItem
  *  ProtectedRoute path=`"/browse/my-list"` => component={**MyListIndexContainer**}
      * MyListIndex
      * MyListIndexItem
  *  ProtectedRoute path=`"/browse/watch/:movieId"` => component={**MoviesShowContainer**}
      * MoviesIndexItem