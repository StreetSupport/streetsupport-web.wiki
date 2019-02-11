When a new location joins the Street Support Network, we need to do a few things manually:

* add location details to database
  1) add city via the admin portal
  2) rebuild the admin and web projects in travis-ci to pull down the new location info
* add user as an admin
* get hub header illustration from alex
* create new og image for new location
* gather emergency help copy
* in streetsupport-web, run the gulp task ```gulp -new-location --locationId wigan-and-leigh --locationName Wigan and Leigh``` where the location id and name match those you entered into the database
* update the generated files in ```pages/{locationId}``` and ```partials/{locationId/```
* add hub as a location in the blog
* add new empty page, using the template `hub-home-page`
* set the city to public via the admin portal
* push new location pages to github to trigger build