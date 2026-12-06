<p align="center">
  <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/readme-icon.png" alt="Life Dashboard icon" width="128" height="128">
</p>

<h1 align="center">Life Dashboard Year Card</h1>

<p align="center">
  <b>A year of any sensor on your Home Assistant dashboard, one square per day.</b><br>
  Steps, sleep, screen time, workouts or anything else with long-term statistics, colored by thresholds you set.
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=owen282000&repository=life-dashboard-year-card&category=plugin"><img src="https://img.shields.io/badge/Marketplace-Listed-41BDF5" alt="Listed in the Home Assistant Marketplace"></a>
  <a href="https://github.com/owen282000/life-dashboard-year-card/releases/latest"><img src="https://img.shields.io/github/v/release/owen282000/life-dashboard-year-card?label=Release&color=30b77e" alt="Latest release"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-2026.3%2B-41BDF5" alt="Home Assistant 2026.3 or newer"></a>
  <a href="https://github.com/owen282000/life-dashboard-year-card/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/owen282000/life-dashboard-year-card#install"><b>Install</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/owen282000/life-dashboard-year-card#configure">Configure</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/owen282000/life-dashboard-year-card#works-with-any-sensor">Any&nbsp;sensor</a>
  &nbsp;·&nbsp;
  <a href="https://owen282000.com/life-dashboard/">Website</a>
</p>

<!-- life-dashboard:nav -->
<p align="center">
  <sub>Life Dashboard: <a href="https://github.com/owen282000/life-dashboard-companion-app">Android app</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-companion-app-ios">iPhone app</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-ha">Home Assistant integration</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-stack">Grafana stack</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-sleep-card">Sleep card</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-screen-time-card">Screen time cards</a> &nbsp;·&nbsp; <b>Year card</b> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-activity-card">Activity card</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-before-bed-card">Before bed card</a></sub>
</p>
<!-- /life-dashboard:nav -->

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/readme-hero-phone.png">
    <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/readme-hero.png" alt="The Year card: a grid with one square per day from November 2025 to November 2026, darker for more, with the daily average above it" width="900">
  </picture>
  <br><sub>Sample data from made-up phones. A wide screen shows steps, sleep, screen time and workouts below each other, a phone shows the Sleep tab.</sub>
</p>

The card reads Home Assistant's long-term statistics and draws a year of them: a column per week, a square per day, darker for more.

With the [Life Dashboard app](https://github.com/owen282000/life-dashboard-companion-app) the year is already there: the app sends the steps, sleep and workouts that Health Connect or Apple Health already holds, each day on its own date, so the grid is full on day one instead of starting empty today.

<a href="https://play.google.com/store/apps/details?id=com.owen282000.lifedashboard&referrer=utm_source%3Dgh-yearcard-readme%26utm_medium%3Dreadme"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="60" align="middle"></a> <a href="https://apps.apple.com/app/apple-store/id6824075761?pt=128699800&ct=gh-yearcard-readme&mt=8"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/badges/app-store.png" alt="Download on the App Store" height="40" align="middle"></a>

The card also works without Life Dashboard, with [any sensor](https://github.com/owen282000/life-dashboard-year-card#works-with-any-sensor) that has long-term statistics, such as one from Fitbit, Garmin, Withings or Home Assistant's Companion app. Such a sensor starts on the day it was added.

## What you get

- **A year at a glance.** One square per day, in four steps of one color. A day that counted nothing is gray, a day without data is nearly blank, so a gap reads as a gap.
- **Several metrics in one card.** Switch between them with the buttons above the grid, or show them all below each other.
- **Your own scale.** Thresholds per metric, such as 4000, 7000 and 10000 steps. Without them, steps, sleep, screen time and exercise get sensible ones, and any other sensor gets a scale from its own values.
- **The figures above it.** The daily average, the days that reached your highest threshold, and the best day with its date.
- **This year, and the ones before.** The calendar year or the last twelve months, with buttons to page back a year at a time.
- **Every day on demand.** Hover or tap a square for its date and value. On a keyboard, focus the grid and use the arrow keys, Home and End. Screen readers get the months as a table.
- **Your locale and theme.** English, Arabic, Chinese, Dutch, French, German, Hindi, Hungarian, Italian, Japanese, Portuguese and Spanish, the week starting where your profile says, and your theme's colors in light and dark.

<p align="center">
  <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/screenshot-light.png" alt="The Year card with the steps of the last twelve months: the daily average, the days at 10,000 or more, the best day, and a tooltip on one square" width="900">
  <br><sub>Sample data: 10,856 steps a day on average, 178 days at 10,000 or more, and the best day at 25,959 steps on 29 August.</sub>
</p>

## Install

What you need:

- Home Assistant 2026.3 or newer.
- A sensor with long-term statistics, which means it has a state class. The sensors of the [Life Dashboard integration](https://github.com/owen282000/life-dashboard-ha) count too: the card reads the history the integration keeps for them.
- For a year that is already filled in: the Life Dashboard app on your phone, and a watch or fitness app that writes to Health Connect or Apple Health.

### Through the Home Assistant Marketplace

In **Settings > Marketplace** (HACS before Home Assistant 2026.11), search for **Life Dashboard Year Card** and download it. The button opens it in your Home Assistant straight away:

[![Open your Home Assistant instance and open this repository in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=owen282000&repository=life-dashboard-year-card&category=plugin)

If the search finds nothing, your Home Assistant has not refreshed its list yet. Until it does, add the repository yourself: the three dots, **Custom repositories**, and `https://github.com/owen282000/life-dashboard-year-card` as the type **Dashboard**.

On storage mode dashboards the resource is registered for you. If your dashboards are in YAML mode, add it yourself:

```yaml
lovelace:
  resources:
    - url: /hacsfiles/life-dashboard-year-card/life-dashboard-year-card.js
      type: module
```

### By hand

Copy `dist/life-dashboard-year-card.js` into the `www` folder of your Home Assistant configuration and add it as a resource of the type JavaScript module with the URL `/local/life-dashboard-year-card.js`.

### Is it working?

After downloading, refresh your browser. Until you do, the dashboard shows "Custom element doesn't exist: life-dashboard-year-card".

You should now see a grid with a square for every day the sensor has statistics. A few squares or none is normal for a new sensor: Home Assistant writes statistics once an hour, starting on the day the sensor was added. A sensor without a state class never gets them, and the card says so. With Life Dashboard, tap **Send history** in the app to fill in the days before.

## Configure

Add the card from the card picker, which has a visual editor, or in YAML. One sensor is enough:

```yaml
type: custom:life-dashboard-year-card
entity: sensor.your_phone_steps_today
```

Several metrics, each with its own name, color and thresholds:

```yaml
type: custom:life-dashboard-year-card
title: My year
period: rolling
layout: rows
metrics:
  - entity: sensor.your_phone_steps_today
    thresholds: [4000, 7000, 10000]
  - entity: sensor.your_phone_last_sleep_duration
    name: Sleep
    color: "#8f7ff7"
    thresholds: [6, 7, 8]
  - entity: sensor.bathroom_scale_weight
    name: Weight
    aggregate: mean
  - entity: sensor.solar_energy_today
    name: Solar
    color: "#e0a030"
```

| Option | Default | Description |
| --- | --- | --- |
| `type` | | `custom:life-dashboard-year-card` |
| `metrics` | | The list of what to show, at most eight. See below |
| `entity` | | Short for one metric with only a sensor |
| `title` | Year | Text at the top of the card |
| `period` | `calendar` | `calendar` for 1 January to 31 December, `rolling` for the last twelve months |
| `layout` | `tabs` | `tabs` shows one metric at a time, `rows` all of them below each other |

Per metric:

| Option | Default | Description |
| --- | --- | --- |
| `entity` | | A sensor with long-term statistics |
| `statistic` | | A statistic id instead of a sensor, for statistics an integration imports without a sensor of their own |
| `name` | the sensor's name | The label on the button or above the grid |
| `color` | by kind, else from a palette | The darkest square's color: a hex value, a color name or a theme variable such as `var(--accent-color)` |
| `thresholds` | by kind, else from the data | Up to six ascending values in the statistic's unit. Three thresholds give four steps of color |
| `aggregate` | `auto` | The day's value: `sum`, `max`, `mean` or `min`. `auto` takes the day's total for a sensor that counts up, and the highest value of the day for a measurement |

Thresholds are in the unit the statistic is kept in: hours for a sleep sensor in hours, minutes for one in minutes. Language, first day of the week and time zone follow Home Assistant.

## Works with any sensor

The card needs no integration of mine. Any sensor that Home Assistant keeps long-term statistics for will do, which means it has a state class: the daily steps of Home Assistant's Companion app, a Fitbit, Garmin or Withings sensor, a `history_stats` sensor for screen time, an energy meter, a rain gauge.

<p align="center">
  <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/screenshot-plain-sensor.png" alt="The Year card with one plain step sensor: the last six weeks are filled, the rest of the year is blank, and a note gives the date the statistics start" width="700">
  <br><sub>Sample data: a step sensor that was added six weeks ago</sub>
</p>

Statistics start on the day a sensor is added to Home Assistant, so the grid starts there too and fills in a day at a time. The card says from which date it has data. The current day shows up within the hour, when Home Assistant writes its statistics.

## Gets more with the Life Dashboard app

The [Life Dashboard app](https://github.com/owen282000/life-dashboard-companion-app) for Android and [for iPhone](https://github.com/owen282000/life-dashboard-companion-app-ios) sends what Health Connect or Apple Health holds to the [Life Dashboard integration](https://github.com/owen282000/life-dashboard-ha), which writes every day into long-term statistics on its own date. Pick one of its sensors and the card reads that history instead of the sensor's own:

- **Steps, sleep and workouts go back in time.** After **Send history** in the app the grid shows the days you already had, as far back as you choose to send, instead of starting today.
- **Screen time starts when you install.** It is Android only, and a phone only hands over about the last week, so that grid fills in from the first sync on. An iPhone has no screen time for apps to read.
- **Nothing to set up.** The card picker starts with the phone's steps, sleep, screen time and exercise, each with its name, color and thresholds.

The app is listed on Google Play and the App Store as Health Data for Home Assistant: <a href="https://play.google.com/store/apps/details?id=com.owen282000.lifedashboard&referrer=utm_source%3Dgh-yearcard-readme%26utm_medium%3Dreadme">€4.99 (US$4.99) once on Google Play</a> and <a href="https://apps.apple.com/app/apple-store/id6824075761?pt=128699800&ct=gh-yearcard-readme&mt=8">€6.99 (US$5.99) once on the App Store</a>, with automatic updates and no subscription.

Other ways to install: the Android APK is free [on GitHub](https://github.com/owen282000/life-dashboard-companion-app#install) and on F-Droid, and you can build the [iPhone app](https://github.com/owen282000/life-dashboard-companion-app-ios#build-it-yourself) yourself with an Apple Developer Program membership.

To set it up, install the [Life Dashboard integration](https://github.com/owen282000/life-dashboard-ha) and add it in Home Assistant, scan its pairing code with the app, grant access to your health data, and tap **Sync Now** and then **Send history**. Its README has the steps.

## Colors

The colors of the four kinds the card recognizes are CSS variables, so a theme can set them. A `color` on a metric always wins.

| Variable | Default |
| --- | --- |
| `--life-dashboard-year-steps` | `#30b77e` |
| `--life-dashboard-year-sleep` | `#8f7ff7` |
| `--life-dashboard-year-screen-time` | `#e0a030` |
| `--life-dashboard-year-workouts` | `#4a9be8` |

## Part of Life Dashboard

This card sits on top of Life Dashboard's other parts, and you only install the ones you need. More at [owen282000.com/life-dashboard](https://owen282000.com/life-dashboard/).

<p align="center">
  <b>On your phone</b><br>
  <a href="https://github.com/owen282000/life-dashboard-companion-app"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/android-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/android-dark.png" alt="Android app: Health Connect and screen time, on Google Play and F-Droid" width="150"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-companion-app-ios"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/ios-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/ios-dark.png" alt="iPhone app: Apple Health and your watch, on the App Store" width="150"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/owen282000/life-dashboard-protocol"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/wire-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/wire-dark.png" alt="Life Dashboard Protocol" width="195"></picture></a><br>
  <sub>one open, signed payload, so anything can receive it</sub>
</p>

<p align="center">
  <b>Where the data goes</b><br>
  <a href="https://github.com/owen282000/life-dashboard-ha"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/ha-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/ha-dark.png" alt="Home Assistant: the integration, with sensors and all your history, in the Marketplace (HACS)" width="150"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-stack"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/stack-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/stack-dark.png" alt="Grafana stack: Postgres, dashboards and MCP, with Docker" width="150"></picture></a>
  <a href="https://owen282000.com/life-dashboard/health-connect-webhook/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/own-server-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/own-server-dark.png" alt="Your own server: any webhook, or MQTT, guide on owen282000.com" width="150"></picture></a>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/bracket-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/bracket-dark.png" alt="" width="560"></picture><br>
  <sub>Cards and add-ons for Home Assistant</sub><br>
  <a href="https://github.com/owen282000/life-dashboard-sleep-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-sleep-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-sleep-dark.png" alt="Sleep card: one night, stage by stage" width="78"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-screen-time-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-screen-time-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-screen-time-dark.png" alt="Screen time cards: today, the week and the family" width="114"></picture></a>
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-year-here-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-year-here-dark.png" alt="Year card, you're here: a year of any sensor, one square a day" width="153"></picture>
  <a href="https://github.com/owen282000/life-dashboard-activity-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-activity-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-activity-dark.png" alt="Activity card: daily goals, the week and your streak" width="89"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-before-bed-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-before-bed-dark.png" alt="Before bed card: your phone in the last hour before sleep" width="109"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-wake"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-wake-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-year-card/main/docs/family/chip-wake-dark.png" alt="Wake light: your lights as a wake-up light, with its own card" width="105"></picture></a>
</p>

## Privacy

The card only reads what Home Assistant already gives your browser: the recorder's statistics and the sensors' names. It makes no requests of its own, has no telemetry or analytics, and there's no server of mine in the path.

<!-- life-dashboard:built -->
## How this is built

Life Dashboard is a one-person project, and [Claude Code](https://claude.com/claude-code) writes a large part of the code. I decide what gets built, read every change before it is merged, and test it on my own phones and Home Assistant before a release. Automated checks run on every pull request, and the [AI policy](https://github.com/owen282000/life-dashboard-companion-app/blob/main/AI_POLICY.md) explains what the AI does and what I check.
<!-- /life-dashboard:built -->

## Documentation

- [Changelog](https://github.com/owen282000/life-dashboard-year-card/blob/main/CHANGELOG.md)
- [The Health dashboard](https://github.com/owen282000/life-dashboard-ha/blob/main/docs/dashboard.md) of the integration, to put this card on

## Help and contributing

Bugs go to [issues](https://github.com/owen282000/life-dashboard-year-card/issues) here. Questions go to the integration's [Discussions](https://github.com/owen282000/life-dashboard-ha/discussions). No GitHub account? Use the [feedback board](https://owen282000.com/life-dashboard/feedback/), which needs no account. Everything on it is public, so leave out health data, logs and webhook URLs.

Pull requests are welcome, see [CONTRIBUTING](https://github.com/owen282000/life-dashboard-year-card/blob/main/CONTRIBUTING.md). The card is one JavaScript file with no dependencies and no build step. Security problems go through a [private advisory](https://github.com/owen282000/life-dashboard-year-card/security/advisories/new).

## Support the project

Stars, shares and good bug reports all help. If you want to chip in for the evenings that go into it, there's [Ko-fi](https://ko-fi.com/owen282000). The card stays free and open source (MIT) either way.

MIT licensed. See [LICENSE](https://github.com/owen282000/life-dashboard-year-card/blob/main/LICENSE).

<!-- life-dashboard:footer -->
<p align="center">
  <sub>Made by <a href="https://github.com/owen282000">Owen Vogelaar</a> for the self-hosting and quantified self crowd.</sub><br>
  <sub>Google Play and the Google Play logo are trademarks of Google LLC.</sub><br>
  <sub>Apple, the Apple logo and App Store are trademarks of Apple Inc.</sub>
</p>
<!-- /life-dashboard:footer -->
