# MyBikeCars

Car & bike catalogue data used by the **RTO All Vehicle & Challan Info** app: brands, models,
variants, colours, prices, full variant spec sheets, brand logos and model photos.

All image fields point to files inside this repo, so nothing depends on an outside CDN.

## Layout

| Path | What |
|---|---|
| `index.json` | Version + counts + entry URLs |
| `cars/brands.json`, `bikes/brands.json` | Brand list (logo, model count, `modelsUrl`) |
| `cars/brands/<brand>.json` | One brand with all its models, colours, variants |
| `cars/catalogue.json`, `bikes/catalogue.json` | Everything in one file (brands → models → variants) |
| `cars/variants/<variantId>.json` | Full spec sheet of one variant (overview / specifications / features) |
| `images/cars/logos/<brand>.png` | Brand logos |
| `images/cars/models/<brand>/<model>/NN.jpg` | Model photos (`01` = main photo) |

`bikes/...` and `images/bikes/...` follow the same layout.

## Reading from the app

Base URL: `https://raw.githubusercontent.com/rushitarpretech-hue/MyBikeCars/main/`

1. `index.json` → counts and entry points
2. `cars/brands.json` → brands; open `modelsUrl` for a brand's models
3. each variant has `specUrl` → its spec sheet

Prices are ex-showroom as listed at the time of export (see `version` in `index.json`).

## Photo credits

- `images/cars/models/ford/freestyle/01.jpg` — "2018 Ford KA+ Active Front" by Vauxford, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:2018_Ford_KA%2B_Active_Front.jpg (resized)
- `images/cars/models/ford/freestyle/02.jpg` — "2018 Ford KA+ Active Rear" by Vauxford, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:2018_Ford_KA%2B_Active_Rear.jpg (resized)

The Ford Ka+ Active is the European name of the India-built Ford Freestyle.
