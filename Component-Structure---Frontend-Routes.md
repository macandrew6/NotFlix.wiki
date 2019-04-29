## Frontend Components
***
* Root
  * App
    * Splash
      * SignUp
        * Navbar
        * Home
        * MovieLists
      * SignIn
        * Navbar
        * Home
        * MovieLists

## Frontend Routes
***

  *  Route exact path=`"/"` => component={Splash}
  *  AuthRoute path=`"/signup"` => component={SignupContainer}
  *  AuthRoute path=`"/login"` => component={LoginContainer}
  *  ProtectedRoute path=`"/home"` => component={NavBarContainer}
  *  ProtectedRoute path=`"/home"` => component={Home}
  *  ProtectedRoute path=`"/home/lists"` => component={MovieListsIndexContainer} 