OPENFLIGHTS ROUTE VISUALIZATION

Software requirements
---------------------
- A modern web browser
- Python 3 (used only to start a local web server)
- An internet connection (D3.js is loaded from jsDelivr)

How to run
----------
1. Open Terminal in this project folder.
2. Run:

   python3 -m http.server 8000

3. Open the following address in a browser:

   http://localhost:8000/main.html

4. Stop the server by pressing Control+C in Terminal.

Additional information
----------------------
Do not open main.html by double-clicking it. Browsers normally block local
HTML files from loading data/routes.dat.txt directly, so a local server is
required.

The page contains two D3.js visualizations, their interpretations, and their
design explanations. The source dataset remains in data/routes.dat.txt.
