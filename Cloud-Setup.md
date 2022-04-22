This page walks through how to set up data transmission from field sensors and cameras to our cloud database. 

In general, most things can be set up using the [data API](https://api-sunnydayflood.apps.cloudapps.unc.edu/docs) and [photo API](https://photos-sunnydayflood.apps.cloudapps.unc.edu/docs)

# Adding a sensor site
Sensor site info is stored in a database table called `sensor_surveys`. Make a new site by adding a survey with the `add_survey` function:
1. Navigate to the [data API endpoint](https://api-sunnydayflood.apps.cloudapps.unc.edu/docs#/default/add_survey_add_survey_post)
2. Click the "**Try it out**" button on the right side of the screen.
3. A window with a JSON array is now editable underneath the heading "**Request Body**". Edit this with the site info that you want to add.
4. Press `Execute`

# Editing a sensor site
This is currently only able to be changed by directly editing the table. In the future, an API endpoint on the photo API with be created to edit camera locations.

# Adding a camera site
Camera info is stored in a database table called `camera_locations`. This is currently only able to be changed by directly editing the table. In the future, an API endpoint on the photo API with be created to add and edit camera locations.