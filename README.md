# Föhn — Munich Weather

Föhn is a live weather dashboard for Munich. A living sky follows the forecast: sun, clouds, rain, snow and night. The page shows the hourly temperature, wind, sun times and air quality. The data comes from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0). It needs no API key.

## Features

- An animated sky that matches the current weather and time of day.
- Hourly temperature for the next days, wind direction and gusts, sunrise and sunset.
- Air quality from the Open-Meteo air-quality API.
- To show another place, change `LAT` and `LON` in `public/index.html`.

## Run it locally

The app is plain HTML, CSS and JavaScript. It has no build step.

1. Clone the repository.
2. Start a static file server:

   ```bash
   python3 -m http.server 8000 --directory public
   ```

3. Open <http://localhost:8000>.

## Deploy

The repository has a `wrangler.jsonc` for [Cloudflare Workers static assets](https://developers.cloudflare.com/workers/static-assets/).

```bash
npx wrangler deploy
```

Any other static host (GitHub Pages, Netlify) also works. Upload the `public` folder.

## Contributing

Contributions are welcome.

1. Fork the repository and make a branch for your change.
2. Make your change. Open the page in a browser and make sure that it works.
3. Do not commit secrets, `.env` files or personal data.
4. Open a pull request. Describe what you changed and why.

For a large change, open an issue first so that we can discuss it.

## License

MIT. See [LICENSE](LICENSE).
