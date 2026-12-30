# Winter Sun Atlas

A December travel planner. Enter a daily budget in dollars and a trip length in days, and it lists the destinations that fit, from 64 places across Asia, Europe, Africa, the Americas and Oceania. A particle agent assembles each destination's name out of thousands of glowing dots over a picture of the place, on a slow aurora of purple, pink, turquoise and black.

For each destination the page shows:

- a real photo of the place from Wikipedia (see "Pictures" below)
- a short day-by-day itinerary for your trip length, with the estimated total cost
- typical December low and high temperature, with a °C/°F toggle
- typical air quality (US AQI)
- what to pack
- daily cost per person in USD, from budget travel to mid-range

## Using it

- Type a daily budget, or tap $50, $100, $200 or $400. "Fits" means the mid-range price is within budget. "Tight budget" means only the budget end is.
- Set the trip length from 1 to 14 days, or tap 3, 5, 7 or 10 days. The plan is on the "plan" tab; "Overview" shows air quality, packing and price.
- Search by place or country, filter by snow, sun, city lights, wild or cleanest air, and sort by best match, price, warmth or air quality.
- Click a result to watch the agent build it. "Surprise me" picks one at random.

## Rupees, saved places and the quiz

- **Currency toggle:** switch between $ and ₹. Your budget, the quick-budget buttons, prices, summaries and trip totals all follow. Prices are stored in dollars and converted at about ₹95 to $1 (set `RATE` in `index.html` to change it), rounded to the nearest ₹10.
- **Saved places:** tap Save on any place. The "Saved" filter shows your list, even places outside your current budget. It is kept in your browser, so it stays on this device only.
- **Pick for me:** three questions (type of trip, how warm, daily budget) rank the 64 places and show the top three.

## Pictures

When the page opens in a normal browser (including the GitHub Pages site), it asks Wikipedia for each place's lead photo and shows it behind the place name and in the results list, with a "Photo: Wikipedia" credit that links to the file's page for author and licence. If Wikipedia cannot be reached, or a place has no usable photo, the page draws an illustration instead. Flags, maps and logos are skipped automatically.

For the snow destinations (Lapland, Niseko, Reykjavik, Tromsø, Zermatt, Banff, Sapporo), the page then searches Wikimedia Commons for a wide, large JPEG whose title, categories or description mention snow, winter, skiing, aurora or glaciers and the place name. If it finds one, it replaces the Wikipedia photo and the credit shows the photographer, licence and a link to the source. If not, the Wikipedia photo stays.

To use your own photo for a place, add a `photos` folder next to `index.html` and put a JPEG in it named after the place in lowercase with dashes: `lisbon.jpg`, `rio-de-janeiro.jpg`, `tromso.jpg`, `st-lucia.jpg`. It takes priority over the Wikipedia photo. Use photos you own or that are licensed for reuse.

## Run it

It is a single self-contained file. Open `index.html` in a browser. Fonts load from Google Fonts, so you need an internet connection for the intended typefaces. It is also published with GitHub Pages.

## Data notes

Figures for Lapland, Edinburgh, St Lucia, the Mekong Delta and Costa Rica's Osa Peninsula come from Rough Guides, and part of Vienna's and Goa's from Hostelworld. All other places are estimates based on the daily-cost ranges in the Autopilot and Tripbase country guides, plus general December climate. Temperatures are typical, not forecasts. Air quality is a typical December level, not a live reading. Day plans list well-known sights in rough priority order; check opening hours and winter closures before you go.
