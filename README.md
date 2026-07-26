# Weather Forecasting App

A beginner-friendly weather dashboard built with React. Search for a city to see its current weather, the next few forecast times for today, and a daily forecast for the coming days.

## What the app can do

- Search cities by name, for example `Delhi` or `London`.
- Show the selected city's current temperature, weather condition, and date.
- Show air conditions: feels-like temperature, wind speed, cloud cover, and humidity.
- Show upcoming forecast times for the current day.
- Create a multi-day forecast by averaging the available forecast readings for each day.
- Display loading and error states while weather data is being requested.

## Built with

- **React 18** - builds the user interface.
- **Material UI (MUI)** - provides layout, icons, and styling components.
- **react-select-async-paginate** - provides the searchable city dropdown.
- **OpenWeatherMap API** - supplies current weather and forecast data.
- **GeoDB Cities API (RapidAPI)** - supplies matching cities and their latitude/longitude.

## Getting started

### What you need

Install these before running the project:

- [Node.js](https://nodejs.org/) (the LTS version is recommended)
- npm (installed automatically with Node.js)
- An OpenWeatherMap API key
- A RapidAPI key with access to the GeoDB Cities API

### Install and run

1. Open a terminal in the `the-weather-forecasting` folder.
2. Install the project packages:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) if it does not open automatically.

5. Type a city name into the search bar and select a result.

## API configuration

The API settings are currently in:

```text
src/api/OpenWeatherService.js
```

Update the following values with keys from your own accounts:

```js
const WEATHER_API_KEY = "your-openweathermap-key";

headers: {
  "X-RapidAPI-Key": "your-rapidapi-key",
  "X-RapidAPI-Host": "wft-geo-db.p.rapidapi.com",
}
```

> **Important:** API keys should not be committed to a public repository. For a production app, store them in environment variables and access them through a secure backend or a suitable build-time configuration.

## Available commands

| Command | What it does |
| --- | --- |
| `npm start` | Runs the app locally in development mode. |
| `npm test` | Starts the React test runner. |
| `npm run build` | Creates an optimized production build in the `build` folder. |

## How it works

1. **Find a city:** As you type in the search box, the app asks GeoDB Cities for matching cities.
2. **Get coordinates:** Each selected city includes latitude and longitude.
3. **Request weather:** The app sends those coordinates to OpenWeatherMap's current-weather and five-day/three-hour forecast endpoints at the same time.
4. **Prepare the data:** Utility functions select today's upcoming hourly entries and group the forecast entries by day to calculate daily averages.
5. **Display the result:** React updates the current-weather, air-condition, daily, and weekly forecast components.

## Project structure

```text
the-weather-forecasting/
+-- public/                         # Static files served by React
+-- src/
|   +-- api/
|   |   +-- OpenWeatherService.js    # Requests city and weather data
|   +-- assets/                      # Logo, weather icons, and SVG images
|   +-- components/
|   |   +-- Search/                  # City search dropdown
|   |   +-- TodayWeather/            # Current weather, air conditions, today's forecast
|   |   +-- WeeklyForecast/          # Multi-day forecast display
|   |   +-- Reusable/                # Shared layout, loading, error, and date components
|   +-- utilities/                   # Functions for dates, icons, and forecast processing
|   +-- App.js                       # Main app component and data-loading logic
|   +-- index.js                     # React entry point
|   +-- index.css                    # Global styles
+-- package.json                     # Packages and npm scripts
+-- README.md                        # Project documentation
```

## Main files for beginners

- `src/App.js` manages the app's state and decides whether to show the welcome message, loader, error, or weather dashboard.
- `src/components/Search/Search.js` turns a city name into a selected city with coordinates.
- `src/api/OpenWeatherService.js` contains the functions that call the external APIs.
- `src/utilities/DataUtils.js` changes raw forecast data into the smaller data structures used by the interface.
- `src/components/TodayWeather/` displays current conditions and today's remaining forecast times.
- `src/components/WeeklyForecast/` displays the daily forecast summary.

## Troubleshooting

| Problem | Things to check |
| --- | --- |
| No city suggestions appear | Check your RapidAPI key, GeoDB API subscription, and internet connection. |
| Weather data does not load | Check your OpenWeatherMap API key and make sure the key is active. |
| `npm start` fails | Run `npm install` again, then confirm that Node.js is installed. |
| A city returns an error | Try another city or check whether the API request limit has been reached. |

## Ideas for improvement

- Move API keys to environment variables.
- Add Celsius/Fahrenheit switching.
- Save recent city searches.
- Add automated tests for the forecast utility functions.
- Improve error messages by showing the API response reason.
