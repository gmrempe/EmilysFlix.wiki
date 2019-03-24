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
   * /planform
     * planForm
   * /registration
     * SessionForm
   * /payment
     * /creditoption
       * CreditForm
     * /paypaloption
       * Link to PayPal
     * /giftoption
       * GiftForm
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
 * /YourAccount/:user-id
     * UserShow
 * /password/:user-id
     * PasswordForm
 * /email/:user-id
     * EmailForm
 * /profiles/manage/:user-id
     * ProfilesForm