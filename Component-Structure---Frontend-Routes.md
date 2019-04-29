## Frontend Components
***
* Root
  * App
    * Splash
      * SignUp
      * SignIn
        * Navbar
        * Home
        * MovieLists

## Frontend Routes
***

  *  Route exact path=`"/"` => component={**Splash**}
  *  AuthRoute path=`"/signup"` => component={**SignupContainer**}
  *  AuthRoute path=`"/login"` => component={**LoginContainer**}
  *  ProtectedRoute path=`"/browse"` => component={**NavBarContainer**}
  *  ProtectedRoute path=`"/browse/search/:searchParams"` => component={**SearchBarContainer**}
  *  ProtectedRoute path=`"/browse"` => component={**Browse**}
  *  ProtectedRoute path=`"/browse/genres"` => component={**GenresIndexContainer**} 
    * GenresIndex
    * ProtectedRoute path=`"/browse/genres/:genreId"` => component={**GenresShowContainer**}
      * GenresIndexItem
  *  ProtectedRoute path=`"/browse/my-list"` => component={**MyListIndexContainer**}
      * MyListIndex
      * MyListIndexItem
  *  ProtectedRoute path=`"/browse/watch/:movieId"` => component={**MoviesShowContainer**}
      * MoviesIndexItem