# Top Level Components
- ### AuthModal
    Component that renders the popup modal for logging in and signing up available anywhere in the application.

  * #### LoginForm
       Renders the login form inside the AuthModal depending upon AuthModal `authtype` prop.
  *  #### SignupForm
        Renders the sign-up form inside the AuthModal depending upon Authmodal `authtype` prop.

- ### Footer
     Component that displays about links that display basic information about the author and navigation to the author's GitHub and LinkedIn.

- ### FormErrors 
    Small component that renders above an input field when there is a validation error in the form.

- ### HomePage
    Renders the homepage background, welcome message, and homepage search.

- ### ListingEdit 
    Renders the page for editing a listing.

    * #### ListingForm
        Renders the form that the user will submit to edit their listing. Shared with ListingPost with behavior varying according to the `context` prop.

- ### ListingPage 
    Renders the page for an individual listing, including the functionality to view images for that listing, book the listing, and leave a review.
    
    * #### BookingBox
        Renders the small box that a user can interact with to explore availability or book a listing. Also displays currently existing or previous booking information if it exists.
    * #### ConfirmBooking
        Renders the booking confirmation modal when a user selects dates and clicks the "Reserve Listing" button.
    * #### DeleteListing
        Renders the delete listing confirmation modal when a user that owns the specific listing of this page clicks on the "Delete Listing" button.
    * #### ImageViewer
        Renders the image viewing overlay that appears when a user clicks on an individual image pertaining to the listing or clicks on the "Show All Images" button.
    * #### ReviewCreate
        Renders the form to create a review to the page if the user has a previously completed booking at this listing and has not yet reviewed the listing.
    * #### ReviewSection
        Renders all of the existing reviews that users have posted on this listing.

- ### ListingPost
    Renders the page for creating a new listing.

    * #### ListingForm
        Renders the form that the user will submit to post their new listing. Shared with ListingEdit with behavior varying according to the `context` prop.

- ### ListingSearch
    Renders the page showing the various listing options when a user clicks on the "Listings" navigation link or submits a search form.

- ### Navigation
    Renders the navigation bar at the top of the page. The navigation component renders differently according to the current location.pathname

    * #### ProfileButton
        Renders the profile button that a logged in user will see at the top right of the page on the navigation bar, which renders a dropdown displaying profile information for the logged in user and a button to logout.

- ### SearchBar
    Renders the search bar that appears on the homepage as well as on the navigation bar, as well as handling all of its logic. Renders differently according to the current location.pathname.

- ### SearchOverlay
    Renders the dark transparent and/or blurred overlay that appears over the page when the user begins typing in a search.

