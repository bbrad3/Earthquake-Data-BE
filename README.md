# Earthquake-Data-BE

The original Express and PostgreSQL backend for Earthquake Visualizer. I built
it to practice account management, saved locations, database relationships,
and working with third-party APIs. The frontend used it to look up and display
earthquakes and saved places on an interactive globe.

The [live Earthquake Visualizer](https://earthquake-visualizer-sand-two.vercel.app/)
fetches the USGS Past Day feed directly in the browser. This backend is
undeployed. See the [frontend README](https://github.com/bbrad3/Earthquake-Data-FE#readme)
for the live demo setup and the original UI wireframes.

## Original API

The following routes are registered in the Express server. They document the
original backend code.

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/user/new` | Create an account |
| POST | `/user/login` | Sign in |
| GET | `/user/find` | Look up a user and their saved locations |
| POST | `/user/update` | Update an account |
| DELETE | `/user/destroy` | Delete an account |
| GET | `/locations/all` | List locations from the city catalog |
| POST | `/locations/associate` | Save a location for a user |
| DELETE | `/locations/un-associate` | Remove a saved location |
| GET | `/search/hourly` | Fetch the past-hour earthquake feed |
| GET | `/search/daily` | Fetch the past-day earthquake feed |
| GET | `/search/weekly` | Fetch the past-week earthquake feed |
| GET | `/search/location` | Look up nearby place names through the legacy USGS GeoServe integration |

The time-based routes were designed to read the USGS
[past-hour](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_hour.geojson),
[past-day](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson),
and [past-week](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_week.geojson)
GeoJSON feeds and format the results for the frontend table and globe. The
location route was part of the original location-search work. It was wired to
a place-name service.

## Data model and original goals

Sequelize models users and locations as a many-to-many relationship through
`savedLocation`. Locations store latitude and longitude, and the seed data
populates a city catalog. See the [original entity-relationship diagram](https://github.com/bbrad3/Earthquake-Data-FE/blob/master/public/assets/ERD.png).

The original scope included creating and managing accounts, experimenting
with token-based authentication, and letting people save and remove places.
Adding new cities and searching by a saved location were part of the design.

## Credits

- City data from [SimpleMaps World Cities](https://simplemaps.com/data/world-cities).
