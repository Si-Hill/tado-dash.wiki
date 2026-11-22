# System

The System tab is about Tado CE and the Tado cloud rather than any one room: how much of the daily API allowance you have used, whether things are connected, a few controls, and every Tado CE hub entity.

![The System tab](images/system.png)

## Tado cloud

- **API calls today:** how many Tado API calls you have used against the daily limit, as a bar (green, then amber and red as you get close) and when it resets.
- **The boxes** under it show the state of the connection. A green box is healthy, red needs a look:

| Box | What it says |
| --- | --- |
| Internet bridge | Whether Tado CE can reach your Tado Internet Bridge. |
| Token | Whether the Tado sign-in is valid. |
| HomeKit | Whether the local HomeKit link is connected. |
| API status | Tado's API status. |
| Geofencing | Whether geofencing is connected. |
| Polling | How often Tado CE reads Tado. Click it for an explanation, and a button to Tado CE's settings. |
| Last sync | When Tado CE last read Tado. Red if it is more than three polls old. |
| Next sync | When the next read is due. |
| Data freshness | (Tado CE 5.) How old the room readings are. Hover for how long ago the last full sync was. |

## Tado CE

A second group of boxes, by default the boiler flow and output temperatures, the weather compensation target, the outside temperature and the home insight count. What is in it is up to you: see Settings below.

## Controls

- **Resume all schedules:** cancels every manual override, so every room follows its schedule. It's greyed out while every room already is. **Refresh schedules** fetches the schedules from Tado again (it uses API calls).
- **Presence mode:** Auto, Home or Away.
- **Override duration:** how long a manual change lasts by default: Tado mode, until the next time block, a timer, or manual.
- **Override timer:** the length of that timer in minutes.
- **Quota reserve:** keeps some API calls back for manual actions.

Selected options are orange. Which controls you see depends on what Tado CE provides.

## The lists at the bottom

Every other Tado CE hub entity is in an expanding group below the controls (for example *Boiler & weather compensation*, *API & sync* and *Home*), with its name, entity ID and value. **Click a row to copy its entity ID.** Click a group's heading to fold it.

## Settings

![System settings](images/settings-system.png)

Every sensor Tado CE provides on the hub is listed A to Z, each with a three-position switch:

- **Off:** it's not a box, so it is in the lists at the bottom of the page.
- **Cloud:** it's a box in the Tado cloud group.
- **CE:** it's a box in the Tado CE group.

Choosing a position never reorders the list. A figure you move to a group joins the end of that group.

**Reordering the boxes:** drag them (with a mouse) within their group. The order is saved. **Click a box** to copy its entity ID (Polling opens its explanation instead).

**Reset to defaults** puts the two groups back as they were on a fresh install.

On a phone the boxes are one line each, two to a row, with short names (for example "Bridge" and "WC target").
