188 Earth Monitor — Map + Inside-Out View + Location Search

Files:
- index.html

New features in this version:
- Location search by place name (using Nominatim / OpenStreetMap geocoding).
- "Use My Location" button using the browser's geolocation API.
- Centers the map and drops a marker for the selected/located position.
- All previous functionality remains:
  * Weather tiles (clouds, precipitation, temperature, wind).
  * Earthquakes with time window and depth filters + conceptual packet metrics.
  * Volcano markers with status-based colors.
  * Inside-out radial lens + 188 / 666 Packet Lens modes.

Setup:
1. Open index.html in a text editor.
2. Replace YOUR_OPENWEATHERMAP_API_KEY_HERE with your OpenWeatherMap API key.
3. Replace VOLCANO_FEED_URL with a real volcano GeoJSON endpoint (if desired).
4. Open index.html in a browser, or host it with any static web server.

Notes:
- Location search uses the public Nominatim (OpenStreetMap) geocoding API in this demo.
  For heavy use or production deployment, you should host or configure your own geocoding service
  in accordance with the provider's usage policy.
- Geolocation requires the page to be served over HTTPS in most browsers, and the user must grant permission.
