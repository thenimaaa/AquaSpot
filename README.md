# AquaSpot - Public Water Cooler Finder

AquaSpot is an open and community-driven interactive map designed to help people easily locate public water coolers. This project allows users to not only find nearby drinking water sources but also to contribute by adding new locations or updating the status of existing ones. The application is built to be fast, serverless, and mobile-friendly.

<img width="1920" height="888" alt="Image" src="https://github.com/user-attachments/assets/6300b6d0-036a-45fa-a073-fe134cd8b8c7" />
<br>
<br>
<img width="1916" height="888" alt="Image" src="https://github.com/user-attachments/assets/b6076e36-8e5a-47d2-9648-04550b81aa63" />

## Key Features

- **Interactive Map**: Displays all water cooler locations with clear icons indicating their status (`Operational`, `Broken`) and water temperature (`Cold`, `Cool`, `Icy`).
- **Find & Route**: Automatically detects the user's location and calculates the fastest route to the nearest operational water cooler using Leaflet Routing Machine.
- **Community-Driven**: Users can easily add new water coolers or edit existing information with a simple click on the map.
- **Serverless Backend**: Powered by a Cloudflare Worker that handles all API requests for fetching, adding, and updating data.
- **Robust Database**: Utilizes Cloudflare D1 (serverless SQLite) to store and manage water cooler data and user interactions.
- **Rate Limiting**: A backend mechanism limits each user (by IP address) to 3 submissions or edits per day to prevent spam and abuse.
- **Location Search**: An integrated search bar allows users to quickly find and navigate to specific neighborhoods or streets using Nominatim.
- **Responsive UI**: A clean, modern, and mobile-first interface ensures a seamless experience on any device.

## Tech Stack

- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Mapping**: [Leaflet.js](https://leafletjs.com/) with [OpenStreetMap](https://www.openstreetmap.org/) tiles
- **Backend**: [Cloudflare Workers](https://workers.cloudflare.com/)
- **Database**: [Cloudflare D1](https://developers.cloudflare.com/d1/)
- **Geocoding & Search**: [Nominatim API](https://nominatim.org/release-docs/latest/)
