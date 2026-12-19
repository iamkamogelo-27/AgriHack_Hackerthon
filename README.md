# SmartFarm 🌱

**Farm inputs for less.** SmartFarm helps small-scale farmers in Vhembe, Limpopo spend less on seed, fertilizer and equipment, with a budget planner, supplier price comparison, group buying pools, exact-amount requests and a practice checkout.

Built for **LVH Agri-Hack 2026**.

SmartFarm is a **static, installable web app (PWA)**. There is no backend, database service or account system to set up. Everything runs in the browser and is saved on the device, and it works offline after the first visit.

## Features

- **Farm plan:** seed and fertilizer needs worked out from your crop, farm size and sensor readings (soil moisture, pH, N/P/K, temperature, humidity).
- **Weather alerts:** a 7-day forecast with warnings for hail, strong wind and heavy rain, each with suggested actions.
- **Supplier comparison:** the same product from different Vhembe suppliers side by side, including delivery terms.
- **Buying pools:** join a pool with other farmers to unlock lower tiered prices.
- **Exact-amount requests:** ask a supplier for exactly the amount you need and negotiate with offers and counter-offers.
- **SmartPay checkout:** an imitation payment gateway (card, Instant EFT, mobile wallet) with receipts. **No money moves.**
- **Two roles:** farmer and supplier views, with orders and notifications for both.
- **Light and dark themes**, self-hosted fonts and a strict Content Security Policy.

## Quick start

Serve the folder with any static web server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open the address it prints. No build step and no dependencies.

### Try it out

Two sample accounts are included, plus anything you make with **Start my profile**:

| Role | Account |
|---|---|
| Farmer | Thiofhi Ndou (Tshakhuma, Thulamela) |
| Supplier | Rudzani Mudau, Vhembe Agri Supplies |

Pick one on the home page to explore.

## SmartPay test data

`SmartPay.checkout({ amount, item, payer, onResult })` opens the practice checkout. Nothing is sent anywhere.

| Method | How to try each outcome |
|---|---|
| Card | `4242 4242 4242 4242` approved, `5555 5555 5555 4444` approved, `4000 0000 0000 0002` declined, `4000 0000 0000 9995` no funds, `4000 0000 0000 3220` asks for a 3-D Secure code (`123456`). Any future expiry, any 3-digit CVV. |
| Instant EFT | Pick a bank, then Approve or Decline in the pretend banking app. |
| Mobile wallet | Any SA cellphone number and 4-digit PIN. PIN `0000` is rejected. |

On success the order becomes **Paid online**, the seller is notified and a receipt reference (`SP-YYMMDD-XXXXX`) is shown. Closing the checkout leaves the order unpaid so it can be paid later from **My orders**. "Pay on collection" is still offered.

## Configuration

The only settings are in `js/config.js`:

| Setting | Values | Notes |
|---|---|---|
| `WEATHER` | `"auto"` (default), `"sample"` | `auto` fetches a live forecast from [Open-Meteo](https://open-meteo.com/) and falls back to a sample week (hail storm on day 3) when offline. `sample` is steady, handy for demos. |
| `OPENWEATHERMAP_KEY` | string, optional | A free OpenWeatherMap key, used instead of Open-Meteo. Note that any key in client-side code is visible to visitors. |

## Project structure

```
index.html              page shell: home page, start-a-profile form, signed-in app
credits.html            credits
manifest.webmanifest    install-to-home-screen details
sw.js                   offline cache
_headers                security headers for Netlify (strict CSP)

css/
  tokens.css            palette, fonts and light/dark themes (change colours here only)
  fonts.css             self-hosted fonts
  app.css               signed-in app: shell, marketplace, cart, orders, settings
  landing.css           home page and start-a-profile screen
  payments.css          SmartPay checkout

js/
  config.js             settings
  theme.js              applies saved light/dark before first paint
  engine.js             farm maths: seed and fertilizer needs, alerts, tier prices
  data/seed.js          sample crops, products, price tiers and pools
  data/localdb.js       local database: tables, pool/offer/order rules, saving to device
  payments/smartpay.js  the imitation payment system
  app.js                the interface
  pwa.js                registers the offline cache

assets/                 icons, fonts, placeholder picture
tests/engine.test.js    unit tests for the farm engine
```

## Local data

`js/data/localdb.js` keeps tables for profiles, products, pools and price tiers, offers, orders, notifications and payments in memory, and saves a copy to `localStorage` after every change, so everything survives a refresh.

- Sample data is dated relative to the day it was made. A saved copy older than 14 days is replaced with fresh sample data.
- **Settings > Accounts > Erase my data and start again** wipes the device copy.
- Data lives on **one device only**. There is no sync between phones, or between a farmer and a supplier on different devices.
- To go multi-device later, keep the same `SFDB` interface and back it with a real service.

## Deployment

Drop the folder on [Netlify](https://www.netlify.com/); the `_headers` file is picked up automatically. On other hosts (GitHub Pages, Cloudflare Pages, nginx, etc.), add the same headers in their own settings. GitHub Pages does not read `_headers`, so the CSP and other security headers will not apply there.

### Updating a deployed copy

`sw.js` lists every file to cache. After changing any file, bump `VERSION` at the top of `sw.js` (and add any new files to `SHELL`), otherwise returning visitors may see the old version once.

## Tests

Requires Node.js 18 or newer.

```bash
node --test
```

## Credits

- Fonts: Bricolage Grotesque and Atkinson Hyperlegible, under the SIL Open Font License 1.1.
- Weather: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).
- All pictures are drawn by the app itself; there are no outside photos.

See [credits.html](credits.html).

## License

No license has been chosen yet. Add a `LICENSE` file (for example MIT) before publishing if you want others to be able to reuse the code.
