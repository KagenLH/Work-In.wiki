### `/`
Shows the login page by rendering the [HomePage](https://github.com/KagenLH/Work-In/wiki/React-Components-List) component.

### `/listings`
Shows all available listings on the platform by rendering the [ListingSearch](https://github.com/KagenLH/Work-In/wiki/React-Components-List) component, or, if a search query parameter is provided, will display only the listings that meet the search criterion.

### `/listings/:id`
Shows the listing page for the listing with the corresponding id in the URL by rendering the [ListingPage](https://github.com/KagenLH/Work-In/wiki/React-Components-List) component.

### `/listings/create`
Provides the form for a user to create a new listing by rendering the [ListingPost](https://github.com/KagenLH/Work-In/wiki/React-Components-List) component.

### `/listings/edit/:id`
Provides the form for a user to edit an existing listing that they own by rendering the [ListingEdit](https://github.com/KagenLH/Work-In/wiki/React-Components-List) component.