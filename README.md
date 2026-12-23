# Vietnam Trip · March 5–15, 2027

Bengaluru → Ho Chi Minh City → Mekong Delta → Phu Quoc → Da Nang & Hoi An → Ha Long Bay → Hanoi → Bengaluru

Open `index.html` in a browser for the interactive itinerary:

- Day-by-day plan with times, notes and tips; tick off activities as you go
- Route map: click a city to filter its days
- Flights table and booking checklist (ticks are saved in your browser)
- Typical March weather and packing list

To edit the plan, change the `DAYS`, `FLIGHTS` and `CHECKLIST` data at the top of the script in `index.html`.

## Printable itinerary (PDF)

`pdf/Vietnam-Itinerary-March-2027.pdf` is a plain A4 itinerary. To regenerate it after editing `pdf/itinerary.html`:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer --print-to-pdf=pdf/Vietnam-Itinerary-March-2027.pdf pdf/itinerary.html
```
