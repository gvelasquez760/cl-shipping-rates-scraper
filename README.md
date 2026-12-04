# cl-shipping-rates-scraper

Turns a table of Chilean shipping rates per commune into a CSV ready to import into WooCommerce.

![Public](https://img.shields.io/badge/visibility-public-green) ![Node.js](https://img.shields.io/badge/Node.js-script-339933) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

## What it is

A WooCommerce store selling all over Chile needed a shipping cost for every commune (1,589 of
them) and every weight range, 15 ranges per commune: about 24,000 rates that nobody wanted to
type by hand. This script reads the rate table (`despacho.csv`), groups it by commune
and writes one CSV row per rate in the column layout of a table-rate shipping plugin's import
(the method id in the code, `betrs_shipping`, is Bolder Elements' *Table Rate Shipping for
WooCommerce*).

### Input: `despacho.csv`

One row per commune and weight range. Every commune must have exactly 15 consecutive rows,
because the script cuts the file into blocks of 15.

| Column | Meaning | Example |
|---|---|---|
| `CostoDespachoId` | Row id | `2` |
| `Comuna` | Commune code in the rate table | `1539` |
| `Valor` | Shipping cost in CLP | `2506` |
| `Pmin` | Lower bound of the weight range (decimal comma) | `3,1` |
| `Pmax` | Upper bound of the weight range | `6` |
| `Nombre Comuna` | Commune name, shown as the zone name | `ARICA (XV Región de Arica y Parinacota)` |
| `numberID` | WooCommerce state code for the commune (`CL:<numberID>`) | `1638` |

### Output: `file.csv`

Columns `zone, continent, country, state, postcode, class, weight, price, quantity, volume, cost,
comment, active`. Only these are filled:

| Column | Value |
|---|---|
| `zone` | Commune name, on the first row of each block only (the next 14 rows belong to the same zone) |
| `state` | `CL:<numberID>` |
| `weight` | `Pmin-Pmax`, with the decimal comma turned into a dot (`3.1-6`) |
| `cost` | `Valor` |
| `active` | `1` |

```csv
"zone","continent","country","state","postcode","class","weight","price","quantity","volume","cost","comment","active"
"ARICA (XV Región de Arica y Parinacota)",,,"CL:1638",,,"0-3",,,,"7767",,1
,,,"CL:1638",,,"3.1-6",,,,"2506",,1
```

`output.csv` in the repo is the result of the 2017 run, kept as a sample.

## Stack

- Node.js script (no server runs, despite the `express` dependency)
- [csvtojson](https://www.npmjs.com/package/csvtojson) 1 to read the input
- [json2csv](https://www.npmjs.com/package/json2csv) 3 to write the output

## Getting started

Written for the Node.js of 2017 (Node 8) and not tested on current versions.

```bash
npm install
node server.js   # reads despacho.csv, writes file.csv
```

To use your own rates, replace `despacho.csv` keeping its columns and the 15 rows per commune.
Import the resulting `file.csv` from the table-rate shipping plugin's settings.

`server.js` also holds unfinished helpers (`init`, `addShippingMethod`, `editShippingMethod`)
that tried to create the zones directly through WooCommerce's `admin-ajax.php`. They are never
called and point to a server that no longer exists.

## History

Built in December 2017 to load the shipping rates of a Chilean WooCommerce store. The `develop`
and `feature/es-loader` branches keep the later experiments from that month.

## Status

Unmaintained; kept as a working sample.

## License

[MIT](LICENSE)
