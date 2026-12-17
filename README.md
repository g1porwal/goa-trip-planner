# Goa trip planner

A one-page, mobile-friendly website for a Goa road trip by 3 couples (25 Dec 2026 – 3 Jan 2027, Indore → Pune → Goa). Pick stays, cafes, activities, a food level and a New Year's Eve party, and it shows the group total and the cost per couple against a ₹1 lakh budget right away.

## How to run

Open `index.html` in a browser. No build step or server is needed (Google Fonts load from the internet).

## What's inside

- Plain HTML, CSS and JavaScript, all in `index.html`.
- All the data (stays, cafes, parties, prices) is in the `G` array in the script. Change prices there.
- Picks are remembered in the browser's localStorage (that browser only).
- The "Copy the breakdown" button copies the full breakdown as text.

## About the prices

- Stay prices were checked on Airbnb on 18 Dec 2026 for 6 people. They are not live. Each stay links to its Airbnb listing.
- Party prices are from itsgoa (6 Dec 2026), cafe prices from District (cost for two), and some are estimates. The page marks each price as checked or estimate.
