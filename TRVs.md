# TRV's

The TRV's tab shows every room that has a Tado radiator valve (a Tado serial starting **VA**): one card per room, with a drawing of the valve that fills with how far it is open.

![The TRV's tab](images/trvs.png)

The chips at the top work as they do on [Rooms](Rooms): **Rooms** and **Heating** filter the cards, **Boiler** shows the boiler temperature, and **Compact** and **Settings** are at the top right.

## A valve card

- **The status chip:** *Valve open* (orange) when the valve is open at all, *Valve closed* when it is shut, or *Offline* if Tado reports the valve disconnected. In compact view on a small screen it reads *Open* and *Closed*.
- **The valve drawing:** it fills from the bottom with how far open the valve is, with the percentage in the middle. The pipe either side shows water flowing in (and out, at a speed and colour that follow how open it is) while a room is calling for heat, and is empty otherwise. Click the valve to open Home Assistant's history for the room's climate entity.
- **Three figures:**
  - **TRV:** the valve's own temperature reading *before* any offset. Tado reports the temperature with the device offset already applied, so Tado Dash takes the offset off to show the valve's own number.
  - **Room sensor:** the external room sensor's reading, if the room has one set up in Tado CE.
  - **Offset:** the offset Tado CE applies to the valve, or "not enabled" if Offset Sync isn't on for the room.
- **A battery chip:** green *Normal* or red *Low*. Tado reports the battery only as a state, not a percentage. With several valves in a room, it shows the worst.

Click a card to open the room's page.

## Compact view

The **Compact** chip makes the cards smaller, and on a phone two to a row. The figures become short rows and the status chip says just *Open* or *Closed*.

## The boiler card

The same boiler card as on Rooms, but with a line to each room that has a valve. Hide it, or change how wide it is, in Settings.

## Settings

| Option | What it does |
| --- | --- |
| Show the boiler card | The boiler with a line to each room that has a valve. |
| Columns wide | 2, 3 or 4 columns. |
| Room temperatures / Target temperatures | Show them on each room's boiler chip. |

These are the same boiler options as on Rooms (change one page and the other follows). **Reset to defaults** puts them back to how a fresh install has them.
