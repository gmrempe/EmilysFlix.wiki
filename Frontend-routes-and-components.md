## Components
   * Root
        * App
           * NavBar
           * (Main Component)
           * Footer

## Routes
 Defined in App

 * /
   * Splash
 * /login
   * SessionForm
 * /signup

   * /registration
     * SessionForm
 * /browse
     * ProfileIndex
     * VideoListIndex
       * VideoListIndexItems
         * VideoIndexItem
 * /browse/genre/:listIndex-id
     * VideoListIndex
       * VideoListIndexItems
         * VideoIndexItem
 * /browse/my-list/:profile-id
     * MyListIndex
       * MyListIndexItem
 * /browse?:video-id
     * VideoShow
 * /watch/:video-id
     * VideoShow
 * /YourAccount/:user-id/edit
     * UserForm