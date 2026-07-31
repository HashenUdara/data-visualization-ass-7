AIR ROUTES, TWO ALTITUDES
Interactive D3.js data visualization assignment

SOFTWARE REQUIREMENTS
- A modern web browser (Chrome, Firefox, Edge, or Safari)
- Python 3, or any equivalent local HTTP server
- An internet connection when first loading the page (D3.js is loaded from a CDN)

HOW TO RUN
1. Open a terminal in this project folder.
2. Run:

   python3 -m http.server 8000

3. Open this address in a browser:

   http://localhost:8000/main.html

4. Stop the server with Ctrl+C when finished.

IMPORTANT
- Do not open main.html by double-clicking it. Browsers normally block loading the
  local data file when a page uses the file:// protocol.
- Keep data/routes.dat.txt in its current location.
- The visualizations read and aggregate the supplied dataset in the browser.
- The page is responsive. On narrow screens, scroll horizontally inside a chart
  when needed.

INTERACTIONS
- Visualization 1: change the number of airlines shown, search by airline code,
  and hover or keyboard-focus circles for exact values.
- Visualization 2: change the number of airports, filter to a major airline, and
  hover or keyboard-focus cells to compare both route directions.

DATA NOTE
Each row represents a listed historical route record. The data does not measure
passenger totals, seats, or departure frequency.
