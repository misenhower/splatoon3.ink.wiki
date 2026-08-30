Please feel free to use data from Splatoon3.ink to power your own sites/bots/apps/etc.! There are just a few policies I'd ask you to follow at the bottom of the page.

If you build something cool with this data, please send me a link!
You can reach me on [Twitter](https://twitter.com/splatoon3ink) or via [email](mailto:matt@isenhower.com).
I love seeing all the interesting things people build!! 😃 

## URLs

The following data URLs are available. (Note that these can all be accessed via simple `GET` requests.)

* **Schedules:** [`https://assets.splatoon3.ink/data/schedules.json`](https://assets.splatoon3.ink/data/schedules.json)
<br>Includes all Regular, Anarchy, and Salmon Run schedules.
* **SplatNet Gear:** [`https://assets.splatoon3.ink/data/gear.json`](https://assets.splatoon3.ink/data/gear.json)
<br>All the gear currently available on SplatNet, including the daily drop.
* **Co-Op:** [`https://assets.splatoon3.ink/data/coop.json`](https://assets.splatoon3.ink/data/coop.json)
<br>The current month's Salmon Run reward gear.
* **Splatfests:** [`https://assets.splatoon3.ink/data/festivals.json`](https://assets.splatoon3.ink/data/festivals.json)
<br>Splatfest history across all regions.

### Region codes

* **US:** The Americas, Australia, New Zealand
* **EU:** Europe
* **JP:** Japan
* **AP:** Hong Kong, South Korea (Asia/Pacific)

### Locales

Locale-specific strings are available at separate URLs for the following languages:

* [`de-DE` Deutsch](https://assets.splatoon3.ink/data/locale/de-DE.json)
* [`en-US` English (US)](https://assets.splatoon3.ink/data/locale/en-US.json)
* [`en-GB` English (GB)](https://assets.splatoon3.ink/data/locale/en-GB.json)
* [`es-ES` Español (ES)](https://assets.splatoon3.ink/data/locale/es-ES.json)
* [`es-MX` Español (MX)](https://assets.splatoon3.ink/data/locale/es-MX.json)
* [`fr-FR` Français (FR)](https://assets.splatoon3.ink/data/locale/fr-FR.json)
* [`fr-CA` Français (CA)](https://assets.splatoon3.ink/data/locale/fr-CA.json)
* [`it-IT` Italiano](https://assets.splatoon3.ink/data/locale/it-IT.json)
* [`ja-JP` 日本語](https://assets.splatoon3.ink/data/locale/ja-JP.json)
* [`ko-KR` 한국어](https://assets.splatoon3.ink/data/locale/ko-KR.json)
* [`nl-NL` Nederlands](https://assets.splatoon3.ink/data/locale/nl-NL.json)
* [`ru-RU` Русский](https://assets.splatoon3.ink/data/locale/ru-RU.json)
* [`zh-CN` 中文(简体)](https://assets.splatoon3.ink/data/locale/zh-CN.json)
* [`zh-TW` 中文(台灣)](https://assets.splatoon3.ink/data/locale/zh-TW.json)

You should use either `id` or `__splatoon3ink_id` (depending on what's available) to find the translation for each object.

### X-Rank Data

There are two X-Rank divisions: Tentatek (Atlantic) and Takoroka (Pacific).
(See [Inkipedia](https://splatoonwiki.org/wiki/X_Battle#Description) for more information.)

* **Tentatek:** [`https://assets.splatoon3.ink/data/xrank/xrank.tentatek.json`](https://assets.splatoon3.ink/data/xrank/xrank.tentatek.json)
* **Takoroka:** [`https://assets.splatoon3.ink/data/xrank/xrank.takoroka.json`](https://assets.splatoon3.ink/data/xrank/xrank.takoroka.json)

Each season's leaderboard and weapon ranking data can be accessed using URLs based on the season's `__splatoon3ink_id` (e.g., `a-2` or `p-2`).
Check out the X-Rank data directory at [`https://assets.splatoon3.ink/data/xrank/`](https://assets.splatoon3.ink/data/xrank/) to see the URL formats for detailed season data.

## Policies

* **Credit:** If you're building something public-facing (like a website, bot, app, etc.), I ask that you include a link or note somewhere in your project crediting [Splatoon3.ink](https://splatoon3.ink) as your data source.
* **Caching:** Data is only updated once per hour, so try to avoid retrieving it more frequently than that. Caching is encouraged.
* **User Agent:** Consider setting a `User-Agent` string when sending requests. If your bot or app starts doing something weird, this makes it easier for me to contact you to let you know so I don't have to block it.
* **Free of Charge:** Any product or service that uses data from Splatoon3.ink should be made available free of charge. (Accepting donations is OK as long as they're optional.)

These terms may change at any time.
If you have any questions please feel free to contact me.
