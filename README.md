# PlaTra

**Pla**ne **Tra**cker: a live dashboard that tells you what plane is flying over your head right now.

Hear a jet overhead and wonder where it's going? PlaTra watches the sky around a location you pick and shows you the closest aircraft: its flight number, registration, make and model, altitude, speed, and which direction to look to spot it. Everything comes from free, public ADS-B data, so there are no API keys, accounts, or subscriptions involved.

It runs as a small web app built with [NiceGUI](https://nicegui.io/), so you can leave it open on a spare monitor, a tablet on the windowsill, or anything else with a browser.

![PlaTra dashboard showing a Southwest 737 MAX southeast of Lawrence, KS, with a table of nearby traffic](docs/screenshots/dashboard.png)

*The closest plane up top (what it is, where it is, and which way to look), local time on the right, and everything else in range listed below.*

## Features

- **Live aircraft tracking:** Polls [adsb.lol](https://api.adsb.lol/) every 10 seconds for every airborne aircraft within a radius you set.
- **Tells you where to look:** Calculates distance and compass bearing from your location, so you can glance at the screen, look out the window, and find the plane.
- **Aircraft identification:** Looks up manufacturer, model, engine type, aircraft class, and weight class from local databases, so you know if that's a regional jet or a heavy widebody.
- **Local time panel:** An ATC style clock showing the time, date, and timezone for your configured location.
- **Nearby traffic table:** Every other plane in range, sorted with its flight, registration, aircraft type, distance, and direction.
- **Dark, auto-refreshing dashboard:** Updates on its own in the browser. Nothing to click.

## How it works

1. Polls the adsb.lol API for aircraft within `RADIUS` nautical miles of a fixed `LATITUDE`/`LONGITUDE`, skipping anything on the ground or missing position data.
2. Computes the distance and bearing from your location to each aircraft.
3. Cross-references each aircraft's type code against two local lookup tables to fill in manufacturer, model, engine, and weight details.
4. Caches the results in a thread-safe in-memory store.
5. The NiceGUI web app reads from that store and renders the closest aircraft in detail, plus a live table of the rest of the nearby traffic.

## Requirements

- Python 3.14+
- [uv](https://docs.astral.sh/uv/)

Dependencies (see `pyproject.toml`):
- [`nicegui`](https://nicegui.io/): web dashboard UI
- [`requests`](https://requests.readthedocs.io/): HTTP calls to the ADS-B API
- [`geopy`](https://geopy.readthedocs.io/): distance calculations
- [`timezonefinder`](https://github.com/jannikmi/timezonefinder) and [`pytz`](https://pypi.org/project/pytz/): local time for the clock panel

## Setup

Clone the repo:

```bash
git clone https://github.com/kjbaterdene/PlaTra.git
cd PlaTra
```

Install dependencies with `uv`:

```bash
uv sync
```

## Configuration

Set your location and search radius at the top of `main.py`. The dashboard picks these values up automatically.

```python
LATITUDE = 38.97691776346717
LONGITUDE = -95.25730774007867
RADIUS = 5          # nautical miles
POLL_INTERVAL = 10  # seconds between API calls
```

Please keep `POLL_INTERVAL` at 10 seconds or higher. adsb.lol is a free community service and doesn't like being polled more often than that.

## Usage

Start the dashboard:

```bash
uv run dashboard.py
```

Then open the address NiceGUI prints in the terminal (usually `http://localhost:8080`).

## Data sources

- Live aircraft positions: [adsb.lol](https://api.adsb.lol/), a free, public ADS-B aggregation API that needs no API key.
- Aircraft model and manufacturer data:
    - Extensive dataset (often incomplete or inaccurate) from the [OpenSky Network](https://opensky-network.org/data/aircraft). It hasn't been updated since August 2025.
    - Basic dataset (more accurate) from the [FAA Aircraft Characteristics](https://www.faa.gov/airports/engineering/aircraft_char_database/aircraft_data) database (spreadsheet).

## Notes and roadmap

- The tracker is centered on a fixed lat/lon rather than your device's live location, so update the constants in `main.py` to point it at your own spot. Automatic location is planned to happen at some point.
- ADS-B coverage depends on how many receivers are in your area. Aircraft without an ADS-B transponder, or outside receiver range, won't show up.
- A Docker image is planned once the project reaches beta.
