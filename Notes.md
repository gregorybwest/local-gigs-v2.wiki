- Scaffold models/controllers/views/routes (write tests)
- [x] Make sure local db working, then check prod db 
- Frontend Views
- Mapbox library? 
- Yelp API
- Filter for upcoming events - tonight/this week/this month etc... 
- Only show events/venues with x distance (using user's location) 

- For event save flow - if selected venue is already in db (map box id already exists) don't save it 

- Nice to have - scrape venue data and create Venue model and store venue data in our database

- Idea - have the map display venues, so user can click and see the venue's schedule

grab users location data - (index based on geolocation?) find closest 10 events from users geolocation data - order by time and display top 10 - if no events returned, expand to 50 miles 