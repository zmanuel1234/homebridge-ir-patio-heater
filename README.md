<p align="center">
  <img alt="IR Patio Heater" src="https://raw.githubusercontent.com/zmanuel1234/homebridge-ir-patio-heater/main/branding/homebridge-ir-patio-heater.svg" width="150">
</p>

# homebridge-ir-patio-heater

[![npm](https://img.shields.io/npm/v/homebridge-ir-patio-heater)](https://www.npmjs.com/package/homebridge-ir-patio-heater)
[![npm downloads](https://img.shields.io/npm/dt/homebridge-ir-patio-heater)](https://www.npmjs.com/package/homebridge-ir-patio-heater)
[![verified-by-homebridge](https://img.shields.io/badge/homebridge-verified-491F59?logo=homebridge&logoColor=white)](https://github.com/homebridge/homebridge/wiki/Verified-Plugins)
[![CI](https://github.com/zmanuel1234/homebridge-ir-patio-heater/actions/workflows/ci.yml/badge.svg)](https://github.com/zmanuel1234/homebridge-ir-patio-heater/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/zmanuel1234/homebridge-ir-patio-heater)](LICENSE)
[![Sponsor](https://img.shields.io/badge/Sponsor-zmanuel1234-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/zmanuel1234)
[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-zmanuel-FFDD00?logo=buymeacoffee&logoColor=black)](https://www.buymeacoffee.com/zmanuel)

Shows remote-only patio heaters, controlled through a Tuya IR blaster, as three HomeKit
tiles per heater:

- **Heater** (switch): the only tile that turns the heater on. On = Power, wait, last level.
  Off = Power.
- **Level** (fan slider, 500 W / 1000 W / 1500 W): changes the level while heating. Off or
  slider to zero does the same as Heater off. It never turns the heater on: picking a level
  while off just remembers it for next time.
- **Out of Sync** (button): flips what HomeKit shows (On ↔ Off) without sending anything.

Rename tiles with `levelName` / `syncName`, or hide Out of Sync with `showSyncButton: false`.

## Requirements

- Homebridge 2 (2.0.0 or later), Node.js 22 (22.19 or later), 24 or 26.
- A Tuya (Smart Life) universal IR blaster with the heater's remote learned or added in the app.
- A Tuya IoT Platform cloud project linked to your app account, with **IoT Core** and
  **IR Control Hub Open Service** authorized. If you already use a Tuya Homebridge plugin,
  reuse its project.

## Installation

Search for **IR Patio Heater** in the Homebridge UI's Plugins tab, or run:

```sh
npm install -g homebridge-ir-patio-heater
```

## Configuration

Configure it in the Homebridge UI, or add a platform to `config.json`:

```json
{
  "platform": "PatioHeater",
  "name": "Patio Heaters",
  "accessId": "<Access ID of your Tuya cloud project>",
  "accessKey": "<Access Secret>",
  "endpoint": "https://openapi.tuyaus.com",
  "heaters": [
    {
      "name": "Left Heater",
      "blasterId": "<IR blaster device ID>",
      "remoteId": "<IR remote device ID>",
      "powerKey": "power",
      "levelKeys": ["500W", "1000W", "1500W"]
    }
  ]
}
```

- **blasterId / remoteId**: in the Tuya IoT Platform, Cloud → your project → Devices. The
  remote you added under the blaster is a device of its own. The Tuya app also shows both
  under Device → ✎ → Device Information → Virtual ID.
- **powerKey / levelKeys**: the button names as the remote shows them in the Tuya app
  (matched case-insensitively). If a name doesn't match, the log lists the available ones.
- **endpoint**: the data center of your app account (Americas, Europe, India or China).

Every other option has a sensible default and is explained in the settings screen and below.

## How the heater is driven

These heaters have three real states: **Off**, **Standby** (power on, not heating) and
**Heating** at a level. The remote's Power button toggles between Off and on; a level button
starts or changes heating, but only when the heater has power.

| HomeKit shows | You do | IR presses |
|---|---|---|
| Off | Heater on | Power → wait `keyDelayMs` → level ×2 |
| On | Move Level slider | level ×2 |
| On | Heater off, Level off, or slider to 0 | Power |
| Off | Move Level slider | level ×2 (remembered for next on) |
| Off | Any off, or Level tapped on | nothing |

Level presses are sent twice (`levelRepeat`, default 2) because the heater ignores a repeated
level, so a missed IR press gets a second chance. Power is a toggle and is always sent once.
If a heater is slow to wake up or far from its blaster, raise its `keyDelayMs` (e.g. 2500).

Requests that arrive together (the Home app often sends on + level at once) are combined
into one sequence. If a press fails, HomeKit is rolled back to what actually happened.

## Getting back in sync

IR is one-way and Power is a toggle, so HomeKit can only be wrong by being inverted.
Look at the heater, then:

| Heater tile shows | Heater itself | Do |
|---|---|---|
| On | Dark, no light | Tap **Out of Sync** → tile shows Off |
| Off | Light on | Tap **Out of Sync** → tile shows On, then turn off normally if you want |
| On | Light on, not heating | Move the **Level** slider (the level press was missed) |

Don't fix it by toggling the Heater tile: every tap sends another Power, so it stays inverted.

For the same reason, `autoOffMinutes` only works with a smart plug, and you should not add
"turn off when everyone leaves" automations without one.

## Optional smart plug (recommended for unattended use)

Set `plugId` to a Tuya smart plug (outdoor, 15 A). Then **off = plug off**, which is always
correct because the heater doesn't remember its state after a power cut. **On** = plug on,
wait `plugPowerUpDelayMs`, Power, level. The plug is polled, so turning it off anywhere marks
the heater off. With a plug, auto-off and away automations are safe.

## Why requests aren't retried

Reading from Tuya is retried on network errors. Pressing a key is not: a request that timed
out may still have reached the blaster, and a second Power press would switch the heater
back. A failed press is reported in the log and HomeKit is rolled back to what is known to
have happened.

## Response time

Each log line shows where the time went, e.g.
`On at 1500W (power 640ms, 1500W 590ms; total 2410ms after HomeKit request)`.
The per-press times are Tuya's cloud accepting the command; the blaster then fires the IR,
usually within a second. Turning on also includes `keyDelayMs` (default 1000) between Power
and the level, which the heater needs to wake up. The plugin itself adds only `debounceMs`
(default 150) to combine on + level requests, and renews its Tuya token in the background.

## Tuya account

Uses the Access ID / Access Secret of your Tuya cloud project with a project-level token.
It never signs in with your app account, so it can share a project with a Tuya Homebridge
plugin without logging that plugin out. The cloud project needs the **IR Control Hub Open Service** API authorized (the Tuya
plugin already uses it for your remotes).

## Development

The plugin and its tests are written in TypeScript (`src/`, `test/`). It's published as
compiled JavaScript (`dist/`), which npm builds on `npm ci`, `npm pack` and `npm publish`.

```
npm ci          # installs and builds
npm test        # runs the tests against the TypeScript sources
npm run check   # type checking
npm run lint    # oxlint
npm run build   # build only
npm run verify  # everything CI checks, including the settings schema and README examples
npm run watch   # rebuilds and restarts a local Homebridge (test/hbConfig) on every change
```

`npm publish` runs `npm run verify` first.

Releases are published to npm by GitHub Actions (`.github/workflows/publish.yml`, the same in the author's other plugins) when a GitHub release is published. The tag must be `v` followed by the version in `package.json`, and **Set as a pre-release** must be ticked exactly for a version with a `-`; a release without notes gets the CHANGELOG section for the version. The workflow runs `npm run release:check`, adds the package and its `SHA256SUMS` to the release, and publishes that package with npm's trusted publishing: a `-dev-` version to npm's `dev` tag, any other pre-release to `beta`, a stable version to `latest` (and then removes an older `beta`). **Run workflow** with a release's tag publishes a release that already exists. CI (`.github/workflows/ci.yml`, also shared) runs `npm run verify` on Node 24 and `npm run test:matrix` on Node 22, 24 and 26. Releases are automatic: a pull request that changes the package must bump the version and add its CHANGELOG section (the `version` job in CI, `.github/scripts/check-version-bump.sh`; changes only to tests, docs, markdown or `.github` need no bump); when it is merged to `main`, `.github/workflows/auto-release.yml` creates the GitHub release for a new stable or `-beta.N` version and starts `publish.yml`; and after publishing, `publish.yml` checks that npm, the git tag and the release agree (`verify-published.sh`). Any other version name (`-rc`, `-dev-`) is still released by hand.

Each version has a section in `CHANGELOG.md`: `## 1.2.3 - date`, an optional one-line summary, then bullets (no Added/Changed/Fixed headings). A release published without notes takes that section as its notes.

## License

MIT
