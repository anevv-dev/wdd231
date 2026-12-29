# WDD231 - BYU IDAHO: Web Frontend Development I

My coursework for WDD 231 at BYU-Idaho, built with HTML, CSS and JavaScript.

## What's inside

| Path | Description |
|---|---|
| `index.html` | Course home page |
| `chamber/` | Website for a Lagos Chamber of Commerce (school project) with a member directory, join form, discover page and weather |
| `final/` | DevHub, a junior developer job board (final project) |
| `week3/` | Week 3 work on JavaScript modules |

## Run it locally

Some pages load data and JavaScript modules, so serve the folder instead of opening the files directly.

1. Clone the repository.
2. In the project folder, run `python -m http.server 8000` (or use the Live Server extension in VS Code).
3. Open `http://localhost:8000`.

## Weather setup

The weather features use the [OpenWeatherMap API](https://openweathermap.org/api). No API key is included.

1. Create your own key on OpenWeatherMap.
2. Replace `YOUR_API_KEY` in `weather-widget.js` and `chamber/scripts/weather.js`.

Please don't commit your key.
