# Science in Action — Eratosthenes v2.1

Open index.html for seven persistent exploration tabs, or open any exploration HTML independently. Embedded CSS/JavaScript; no build, account, network library or server required. Keep the PNG icons and manifest beside the HTML for branding and browser installation support. Core local-file functionality works without internet; source links require internet. No service worker is included, as in the original package; offline access to a previously visited hosted page is not guaranteed.

## Update GitHub Pages
1. Back up the current eratosthenes folder in your science-in-action repository.
2. Extract this ZIP. Copy the CONTENTS of its eratosthenes folder into the existing eratosthenes folder, replacing matching files and adding any missing HTML files. Do not nest a second eratosthenes folder.
3. Commit the changes on the branch currently used by GitHub Pages. Keep the repository name, Pages settings and folder name unchanged.
4. Wait for the Pages deployment to finish, then refresh https://nstrzalk.github.io/science-in-action/eratosthenes/ . Check all seven tabs, particularly Solar Noon, Measuring a Planet and Accuracy and Precision; also open a standalone URL and test on a phone.

The published URL and printed QR code remain unchanged. No deployment was performed during development.

## Scientific models
Seasonal declination uses the retained piecewise sinusoid anchored to idealized equinox/solstice days, not an astronomical ephemeris. Daily elevation uses spherical solar geometry with geometric sunlight and no refraction. The historical reconstruction uses a 6,371 km sphere and the haversine great-circle distance. Simulation observations are independent uniform draws with an additive bias. Instructor Guide is the primary pedagogical reference; solar geometry also follows https://www.gml.noaa.gov/grad/solcalc/solareqns.PDF .

## Development and testing
See DEVELOPMENT-TESTING.md, NUMERICAL-CHECKS.txt and BROWSER-CHECKS.txt. Rendered-content Chromium checks passed; real file/host navigation and device acceptance checks remain outstanding.
