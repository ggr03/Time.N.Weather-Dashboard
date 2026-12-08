<p align="center"><img src="widget-icon-v2.png" alt="Weather Widget icon" width="96"></p>

# Time.N.Weather — Weather Widget

A compact, at-a-glance weather card for every city you care about: local time, date and current conditions, all on one screen. Built for the **Vivaldi Browser Side Panel** and the Vivaldi community, and works as a standalone page in any modern desktop or mobile browser.

**Current version:** 2.3 (2026-12-08) · a single HTML file, no installation, no account, no API key.

<p align="center">
  <img src="screenshots/widget-panel-v2.3.png" alt="Weather Widget in a narrow side panel" width="300">
  &nbsp;
  <img src="screenshots/widget-wide-v2.3.png" alt="Weather Widget at a wider size" width="420">
</p>
<p align="center"><sub>Side-panel width (left) and a wider panel (right) · Cluj-Napoca, Romania · Perth, Australia · Salvador, Brazil</sub></p>

---

## Table of Contents

1. [Using It in the Vivaldi Side Panel](#1-using-it-in-the-vivaldi-side-panel)
2. [What Each Card Shows](#2-what-each-card-shows)
3. [Using the Widget](#3-using-the-widget)
4. [Privacy & Data](#4-privacy--data)
5. [Troubleshooting](#5-troubleshooting)
6. [Version History](#6-version-history)
7. [Credits & License](#7-credits--license)

---

## 1. Using It in the Vivaldi Side Panel

The widget was built for Vivaldi's **Web Panels**, the side panel that keeps a page open next to whatever you are browsing. The time and weather for all your cities are one click away, without opening a tab.

**Set it up**

1. **Download the file.** Open `Weather-Widget.html` above and use **Download raw file** (or **Code → Download ZIP**). Save it in a folder you'll keep, such as `Documents/Weather-Widget/`. The panel points to that location, so don't move the file later.
2. **Open the file in Vivaldi.** Drag it onto a Vivaldi window, or press `Ctrl+O` (`⌘O` on macOS) and pick it. Copy the address from the address bar. It starts with `file:///`.
3. **Add a Web Panel.** Click the **+** (*Add Web Panel*) button at the bottom of the Panel bar, paste the address, and confirm. If the Panel bar is hidden, press `F4`.
4. **Size it.** Drag the panel's edge to set its width. The widget looks best at about **340–420 px**. Vivaldi remembers the width for each panel.
5. **Add your cities.** Search for a city and add it. Your list is saved in the browser, so it's still there the next time you open the panel.

**Tips**

- **Updating:** download the new file and save it over the old one, keeping the same name and folder. Your cities and settings stay.
- **Other browsers:** any browser that can show a page in a side panel or small window works (for example Opera's or Edge's sidebar, or a pinned tab). The widget also works as a normal full-size page on desktop and mobile.

---

## 2. What Each Card Shows

Each city gets its own card, coloured by that city's sky right now. By day the card is bright and dims as the weather closes in: sunny is a bright sky blue with a warm sun glow, partly cloudy a softer blue, snow a pale blue-grey, cloudy and fog grey, rain dark slate and thunderstorms darker still. At night every card is darker than any day card: deep navy when it's clear, near-black when it's cloudy, raining or snowing. The colour updates with the weather, every 15 minutes.

**Left column: time and conditions**

- **City** with its two-letter country code, e.g. *Perth (AU)*
- **Local time**, updated every second
- **Day and date**, e.g. *Sunday, November 29*
- **Animated weather icon and temperature**, e.g. *19°C (65°F)*. Night versions are shown after dark, and strong wind gets its own wind, tornado or hurricane icon.
- **Condition:** Sunny, Clear, Partly cloudy, Cloudy, Fog, Drizzle, Rain, Snow, Showers, Thunderstorms and more. Strong wind is flagged as *Windy*, *Storm-force winds* or *Hurricane-force winds*.
- **Feels like** temperature
- **Today's high and low**
- **Precipitation:** today's chance of rain or snow

**Right column: icons only.** Hover over any icon to see what it means. The icons are animated.

| Icon | Meaning |
|---|---|
| Water drop | Humidity |
| Wind lines | Wind speed, e.g. *17 km/h (11 mph)*; hover for gusts |
| Sun with UV rays | UV index |
| Cloud with particles | Air quality (US AQI) |
| Rising sun | Sunrise |
| Setting sun | Sunset |

On very narrow panels (under 500 px), the icon column moves under the conditions as a two-column grid, so nothing gets cut off.

---

## 3. Using the Widget

- **Units:** the **°C / °F** switch next to **Add** chooses the main units. Metric (°C, km/h) is the default. The other system is always shown after it, smaller and in brackets, so you always have both. Your choice is saved.
- **Add a city:** type at least two letters in the search box, choose from the suggestions, and click **Add** (or press `Enter`).
- **Reorder:** drag a card up or down.
- **Remove:** click the **×** in a card's top-right corner.
- **Refresh:** the weather updates every 15 minutes, and again when you come back to the panel after it was hidden. Clocks tick every second.

---

## 4. Privacy & Data

- Your city list, its order and your unit choice are stored only in your browser's local storage. They survive closing the browser, but don't sync between browsers or devices. Clearing the site data for the page resets the widget.
- The widget has no server, account or tracking. The only network requests go to [Open-Meteo](https://open-meteo.com): city search (geocoding), the weather forecast and air quality. Those requests contain the coordinates of the cities you added.
- It loads no outside libraries. The icons are built into the file.

---

## 5. Troubleshooting

**The Vivaldi Web Panel shows "file not found" or a blank page**
The file was moved or renamed after the panel was created. Open the file again, copy its new `file:///` address, then remove the old panel and add a new one with that address.

**"Weather unavailable" on a card**
The widget couldn't reach Open-Meteo. Check your connection; it tries again on the next refresh or when you reopen the panel.

**No search results appear**
Type at least 2 characters and wait a moment. The search uses the live Open-Meteo geocoding service, so it needs a connection.

---

## 6. Version History

- **2.3 (2026-12-08):** Day and night sky themes. Each card is coloured by its city's current weather: bright when sunny, dimmer when cloudy, darker in rain and storms, and darkest at night. The "UV" label in the UV icon is now light so it can be read. New app icon: the square Nabhas artwork (a sunset over the sea under a crescent moon and constellations).
- **2.2 (2026-12-07):** Animated weather and detail icons from [Meteocons](https://meteocons.com), with day and night versions. New app icon, used as the browser tab icon and the home-screen icon.
- **2.1 (2026-12-02):** °C / °F switch. Metric is the default; the chosen system is shown first and the other follows, smaller, in brackets (temperatures and wind).
- **2.0 (2026-11-29):** Larger cards with a new dark-blue theme. Left column with city, time, date, temperature, condition, feels like, high/low and chance of precipitation; right column with icons for humidity, wind, UV, air quality, sunrise and sunset.
- **1.x (2026-07):** First compact version.

---

## 7. Credits & License

**Created by:** GGR, Maryland, USA
**About:** Weather widget for the Vivaldi Browser Side Panel, built for the Vivaldi community.
**Data:** Weather, air quality and geocoding by [Open-Meteo](https://open-meteo.com).
**Icons:** Weather icons from [Meteocons](https://meteocons.com) by Bas Milius ([MIT License](https://github.com/basmilius/meteocons/blob/main/LICENSE)).

Released under the [MIT License](LICENSE). Copyright © 2026 GGR.
