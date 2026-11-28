# Tado Dash

Tado Dash is a **companion app for [Tado CE](https://github.com/hiall-fyi/tado_ce)**: a Home Assistant sidebar dashboard that shows the rooms, valves and heating data Tado CE already provides. It has no account, no entities and no polling of its own, and it only calls Tado CE's existing services and Home Assistant's standard climate services. Remove it and Tado CE is exactly as it was.

![The Rooms tab](images/rooms.png)

## Requirements

- Home Assistant 2026.11 or newer (it has the Marketplace built in)
- [Tado CE](https://github.com/hiall-fyi/tado_ce) 4.6, or the v5 beta, installed and set up. Tado Dash 0.11.x works with Tado CE up to 5.0.0-beta.1. Tado CE 5.0.0-beta.2 renamed its Resume service, which needs **Tado Dash 1.0.0-beta.1** or later (a pre-release, which also works with 4.6 and the earlier betas).

Installing is covered in the [README](https://github.com/Si-Hill/tado-dash#readme): add `Si-Hill/tado-dash` from the Marketplace with **Add from link**, then add **Tado Dash** under **Settings → Devices & services**.

## The pages

| Tab | What it is for |
| --- | --- |
| [Rooms](Rooms) | One card per room, the boiler diagram, and a page for each room |
| [TRV's](TRVs) | The radiator valves: how open each one is, its battery and its offset |
| [AC](AC) | Air conditioning units, if Tado CE has any (beta) |
| [Analytics](Analytics) | History charts and up to 18 figures for a room |
| [Schedules](Schedules) | Today across every room, and a week for one room |
| [Confidence](Confidence) | What Tado CE has learned about each heating room |
| [System](System) | Tado cloud status, controls, and every Tado CE hub entity |

## Things that work on every page

- **Settings.** Rooms, TRV's, Analytics and System have a Settings button (the cog) that opens a window for that page. Each has a **Reset to defaults** button: click it once to arm it ("Click again to reset"), and again to put that page's settings back to how a fresh install has them. Compact view, card order and your Heat/Cool choices are not reset.
- **Your changes are saved with your Home Assistant user.** Card order, the colours and visibility you choose, and the other options follow you between devices.
- **Click to copy.** Click a figure on Analytics or a box on System to copy the ID of the entity it comes from. Handy for automations and dashboards.
- **Drag to reorder.** Room cards (within their floor), the floors (with the arrows on a floor heading), the Analytics figures and the System boxes. Dragging works with a mouse, not on a touch screen.
- **The Tado CE version** is shown at the top right of the header, so you can see which one Home Assistant is running.
- **On a phone** the layout changes: Compact and Settings become small buttons at the top right, the Analytics room picker becomes a dropdown grouped by floor, and the figure boxes are one line each.

![Tado Dash on a phone](images/phone-rooms.png)

## After an update

After you update Tado Dash from the Marketplace and restart Home Assistant, a page that was already open still has the old version. A small orange pill in the header says **"You are viewing a previous version. Refresh the page to see the latest version."** Refresh the page and it goes away. (The first update from a version before 0.10.1 can't show it, because the open page predates the check.)

## Missing or empty things

- **The AC tab is not there.** It only shows when Tado CE has an air conditioning zone.
- **Confidence figures are missing.** Enable Tado CE's *Confidence*, *Heating Rate*, *Thermal Inertia* and *Preheat Time* sensors, which are disabled by default. Missing sensors are simply left out. The outside temperature likewise needs Tado CE's *Outside Temp* sensor, and the air and comfort figures on Analytics need Tado CE's environment sensors.
- **A card shows no temperature.** Tado CE hasn't reported one yet; wait for its first sync.
- **A "script error" in the Home Assistant log after updating.** Fixed in 0.11.2. Update, then refresh the page.

## Reporting problems

Open an issue at [github.com/Si-Hill/tado-dash/issues](https://github.com/Si-Hill/tado-dash/issues). It helps to say which Tado CE version you run (it's in the header) and which browser. The air conditioning pages are built from Tado CE's source and have not been tried on real hardware, so reports from anyone with an AC are especially welcome.

Tado Dash is not affiliated with Tado or the Tado CE project.
