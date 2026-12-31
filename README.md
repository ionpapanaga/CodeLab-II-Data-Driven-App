# Currency Converter

A desktop currency converter written in C++ with openFrameworks. Type an amount,
pick two currencies, and the result updates as you type.

![Converting yen to pounds](docs/images/02-conversion.png)

## What it does

- Converts between 31 currencies, with exact decimal arithmetic
- Finds a currency by code or name as you type (`jp`, `dollar`)
- Explains invalid amounts, such as `abc`, `-5` or `12,34`
- Charts the chosen pair over 14 days
- Shows the same amount in five other major currencies
- Keeps the last rates on disk, so it still works offline
- Shows the raw API response, status, size and timing

## Where the rates come from

1. **[FreeCurrencyAPI](https://freecurrencyapi.com/docs/)**, when a key is set.
2. **[Open daily archive](https://github.com/Sungorus/rates-api)**, when there is no key or the API reports a fault. It also supplies the chart, because the free API plan does not allow date ranges.
3. **Rates saved on this computer**, when there is no connection.

The window always states which one is in use. Rates are for information only.

### Setting your key

Create a free key at <https://app.freecurrencyapi.com/register>, then do one of these:

- set an environment variable called `FREECURRENCY_API_KEY`, or
- copy `bin/data/api_key.example.txt` to `bin/data/api_key.txt` and put only the key in it.

Git ignores `api_key.txt`, so the key stays off GitHub.

## Build and run

Place this folder in `apps/myApps` inside openFrameworks 0.12.1.

- **Xcode:** open `CurrencyConverter.xcodeproj` and press Run. With another openFrameworks version, first import the folder in the Project Generator and press *Update*.
- **Terminal:** `make Release && make RunRelease`

## Tests

```sh
cd bin
./CurrencyConverter --run-tests                                        # Linux
./CurrencyConverter.app/Contents/MacOS/CurrencyConverter --run-tests   # macOS
```

The tests use sample replies and need no network or key.

## Code layout

```
src/
  ofApp            builds the window and connects events
  model/           rules and data: no drawing, no network
    Decimal          exact fixed-point numbers
    AmountParser     checks typed amounts
    RateTable        one day's rates and cross-rate conversion
    ConverterModel   current choices and results
    Currency         supported currencies
  data/            downloading and parsing
    DownloadQueue    background requests, handled on the main thread
    RateRepository   chooses the source and announces new rates
    RateParser       reads each JSON format
  ui/              controls that draw and report input
  tests/           table-driven checks
```

## Keys

| Key | Action |
| --- | --- |
| Tab | Next field |
| Letters in a currency field | Filter the list |
| Up, Down, Return | Choose from the list |
| Escape | Close the list |

## Credits

IBM Plex fonts, SIL Open Font License (see `bin/data/fonts`).
