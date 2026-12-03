# Aham Brahmasmi — Panchang

A Hindu calendar: Panchang, Kundali and festivals, for any date and any of
44 places.

**Live: https://md25mdes14001-cyber.github.io/aham-brahmasmi/**

## It runs in your browser

Everything here is computed on your device from an astronomical ephemeris.
There is no server, no account, no database and no analytics. Nothing you
enter — including birth details on the Kundali screen — is sent anywhere,
because there is nowhere for it to go.

It also means the calendar keeps working without a signal once the page has
loaded.

## What it covers

Six sections, all of them working offline once the page has loaded.

- **Panchang** — tithi, nakshatra, yoga, karana and vara, with sunrise,
  sunset, moonrise and moonset, plus Rahu Kaal, Abhijit, Brahma Muhurta and
  the day and night Choghadiya.
- **Kundali** — a birth chart in both North and South Indian styles, with
  Vimshottari Dasha, the sixteen divisional charts and Ashtakavarga.
- **Festivals** — a full year, and for every date the rule that decided it
  (sunrise, madhyahna, aparahna, pradosh or nishita). Calendars disagree
  because they apply different rules; this one says which it used, so a
  difference can be explained rather than argued about.

- **Materials** — a reference on common puja materials: what they are
  usually made of, and what tradition and evidence each say. It is a
  reference, not a check on a specific product, and it says so.
- **Rituals** — the daily cycle, with Brahma Muhurta computed for your city
  and date rather than printed as a fixed time.
- **Learn** — principles with their sources. Course progress reads zero,
  because no lessons are written yet and nobody has taken any.

Hindi and English throughout.

## Not here yet

Accounts, civic reports, circles and events need a server and a database.
They are built and tested but not deployed, so they are left out rather
than shown as a sign-in form with nothing behind it.

## Accuracy, honestly

The engines carry 584 assertions. Tithi boundaries are checked against an
independent moon-phase routine, the ascendant is converted back to the
horizon and confirmed to be rising in the east, Ashtakavarga is checked
against its classical total of 337, and Makar Sankranti against the real
solar ingress.

What that does **not** mean: these dates have never been compared against a
published almanac. Where this differs from one, the difference will be in
which observance rule was applied — which is exactly why the app shows it.

Ayanamsha is Lahiri (Chitrapaksha) by default; Raman, Krishnamurti and
tropical are also available. Samvat year boundaries are provisional and the
app says so on screen.

## This repository

Built files only. The source lives in a separate private repository; this
one exists to serve the site.
