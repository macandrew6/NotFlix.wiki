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
  *  ProtectedRoute path=`"/browse"` => component={**SearchBarContainer**}
  *  ProtectedRoute path=`"/browse"` => component={**Browse**}
  *  ProtectedRoute path=`"/browse/lists"` => component={**MovieListsIndexContainer**} 
    * MovieListsIndex
    * ProtectedRoute path=`"/browse/lists/:listId"` => component={**MyListIndexContainer**}
      * MovieListsIndexItem
  *  ProtectedRoute path=`"/browse/my-list"` => component={**WatchListIndexContainer**}
  *  ProtectedRoute path=`"/browse/watch/:movieId"` => component={**MovieShowContainer**}
    * ProtectedRoute path=`"/browse/
