# CivicFix Nepal — Complete Practice Website

A responsive frontend demonstration with:
- Citizen issue reporting form
- Photo upload with preview (up to 3 MB)
- Interactive OpenStreetMap maps (Leaflet)
- Manual map pin and browser GPS location
- Issue cards, category/status filters and map markers
- Local demo admin page for status updates
- Responsive mobile layout

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser, or serve the folder with VS Code Live Server.
3. Allow internet access for the OpenStreetMap tiles, Leaflet library and fonts.
4. Allow location permission to use the GPS button. You can also tap the map to set a pin.

## Publish on Netlify
Upload the extracted folder (the folder containing `index.html`) to Netlify Drop. Do not upload only the ZIP.
Netlify hosts the static frontend. Reports are still stored locally in each browser and are NOT shared between visitors.

## Important limitations
- This is a frontend practice demo, not a production civic reporting service.
- `localStorage` means reports and status updates exist only in the same browser/device.
- There is no real municipal connection, shared database, user accounts, admin authentication, or secure image storage.
- The admin page is a demo and must not be treated as a secure admin system.
- Map tiles need internet. Browser geolocation generally requires HTTPS or localhost and user permission.
- Do not upload personal, sensitive or identifying photos.

## Hackathon note
The event rules you shared say the actual project must be created during the event. Use this version to learn the concepts and practise. For the event submission, follow organizer rules and build your final project during the permitted time.
