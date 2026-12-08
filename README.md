# StockTickerInfo

A desktop app that looks up a company name from its stock ticker.

## Overview

StockTickerInfo has a Tkinter window with a text field for a ticker symbol. It uses Selenium with Chrome to look up the company name on the web and shows it in the window.

## Features

- Tkinter GUI with a ticker field and a submit button
- Selenium WebDriver scrapes the company name for the ticker
- Result is displayed in the same window
- Single-file app that needs no API keys
- Optional `CHROMEDRIVERPATH` setting for the ChromeDriver location

## Tech Stack

- **Language:** Python
- **Framework:** Tkinter
- **Tools:** Selenium WebDriver, ChromeDriver

## Architecture

One script, `tickToStock.py`, holds the GUI and the scraping code.

## Getting Started

### Prerequisites

- Python 3
- Google Chrome and ChromeDriver
- selenium and python-dotenv

### Installation

```sh
git clone https://github.com/aprameyak/StockTickerInfo.git
cd StockTickerInfo
pip install selenium python-dotenv
```

### Usage

Optionally set `CHROMEDRIVERPATH` in a `.env` file, then run:

```sh
python tickToStock.py
```

## License

MIT. See [LICENSE](LICENSE).
