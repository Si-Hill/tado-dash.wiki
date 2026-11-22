# Schedules

The Schedules tab shows when each room is set to heat, taken from the schedule calendars Tado CE creates (one per room). **It is read-only**: edit a schedule in the Tado app.

![The Schedules tab](images/schedules.png)

## Today across rooms

The first card has one thin bar per room for the current day, from midnight to midnight, with a white line for the time now. A block is a period with a target temperature, labelled with the temperature when it is wide enough to fit.

## A week for one room

Pick a room with the pills (or the dropdown on a phone). Below them is a row for each day of the week, Monday to Sunday, with today marked. Hover a block to see its times and temperature.

### The colours

The colours are on a fixed scale, so a colour always means the same temperature, whichever room or week you are looking at:

- **16 °C and below** is blue
- **19 °C** is green
- **21 °C and above** is orange
- the colours blend in between

## Refreshing from Tado

Tado CE keeps its own copy of each schedule and doesn't re-read it by itself. After you change a schedule in the Tado app:

- press **Refresh schedules** at the top to fetch every room's schedule again, or
- press **Refresh this room** beside the room's name to fetch just that one.

Refreshing uses Tado API calls (roughly 2 to 8 per room), so use it when you have changed something rather than all the time. The card shows when the room was last refreshed from here.

## Notes

- This page has no settings.
- A room appears here if Tado CE has a schedule calendar for it. Hot water appears too, if it has one and its card isn't switched off in the Rooms settings.
