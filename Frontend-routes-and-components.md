## Components
   * Root
        * App
           * NavBar
           * (Main Component)
           * Footer

## Routes
 Defined in App

 * /#this-is-emilysflix
   * Splash
 * /login
   * SessionForm
 * /signup

   * /registration
     * SessionForm
 * /browse
     * VideoListIndex
       * VideoListIndexItems
         * VideoIndexItem
         * VideoShow
 * /browse/genre/:listIndex-id
     * VideoListIndex
       * VideoListIndexItems
         * VideoIndexItem
         * VideoShow
 * /browse/my-list
     * MyListIndex
       * MyListIndexItem
 * /watch/:video-id
     * VideoShow