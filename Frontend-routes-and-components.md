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
  _ * /planform_
     _* planForm_
   * /registration
     * SessionForm
_   * /payment_
     _* /creditoption_
       _* CreditForm_
     _* /paypaloption_
       _* Link to PayPal_
     _* /giftoption_
       _* GiftForm_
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