# Weather App

A simple weather application built with React and Vite. Users can search for a city and view the current weather details, including temperature, humidity, wind speed, and a short description.

## Features

- Search weather information by city name
- Display current temperature and weather condition
- Show humidity and wind speed
- Display the current date and location
- Load Bangalore by default on first visit

## Tech Stack

- React
- Vite
- CSS
- OpenWeatherMap API

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Open the app in your browser at:
   ```text
   http://localhost:5173
   ```

## Build for Production

```bash
npm run build
```

## Project Structure

- src/App.jsx: Main app component
- src/components/weather: Weather display logic
- src/components/search: Search input and button

## Notes

The app uses the OpenWeatherMap API. If you want to use your own API key, update the request in the weather component accordingly.
