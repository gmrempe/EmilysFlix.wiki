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
         * VideoShow
 * /browse/genre/:listIndex-id
     * VideoListIndex
       * VideoListIndexItems
         * VideoIndexItem
 * /browse/my-list
     * MyListIndex
       * MyListIndexItem
 * /watch/:video-id
     * VideoShow