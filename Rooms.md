# Rooms

The Rooms tab is the home page of Tado Dash: a card for every room, grouped by the floors you have set up in Home Assistant, with a boiler diagram at the top. Click a card to open that room's own page.

![The Rooms tab](images/rooms.png)

## The chips at the top

| Chip | What it does |
| --- | --- |
| **Rooms** | Shows every room. |
| **Heating** | Shows only rooms that are heating now. Click it again to go back. The number is how many are heating. |
| **Outside** | The outside temperature from Tado CE (needs its *Outside Temp* sensor). |
| **Boiler** | The boiler output temperature. It turns orange while any room is calling for heat. Click it to open Home Assistant's history for the boiler sensor. |
| **Home** | Only with more than one Tado home: home or away. |
| **Insights** | How many open insights Tado CE has. Click it to go to the [Confidence](Confidence) page. |
| **Compact** (top right) | Smaller cards, so more fit on the screen. |
| **Settings** (top right) | What the page shows. See [below](#settings). |

On a phone Compact and Settings are small round buttons at the top right, and Outside, Boiler and Insights share a row of their own.

## A room card

![Room cards: standby, heating, cooling, a window open, and a manual override](images/card-heating.png)

- **The name and a status chip:** *Standby*, *Heating* (orange), *Window open*, *Preheat due*, *Off* or *Unavailable*. A room with an air conditioner can also say *Cooling*, *Drying* or *Fan*.
- **The temperature** in large figures, with the **humidity** and a **rate chip** beside it: an arrow and degrees per hour showing how fast the room is warming (green) or cooling (red) over the last hour.
- **The target.**
- **A 12-hour chart** of the room's temperature, with the target as a dashed green line. Hover or touch it to read values. The colour is orange while the room is heating and blue otherwise.
- **A line of status:** the schedule block that applies now (or next), or the manual override and how long it lasts.
- **Four buttons:**
  - **Schedule** puts the room back on its Tado schedule.
  - **Boost** presses Tado CE's boost button for the room (only if Tado CE has one).
  - **Manual** holds the target as a manual override. Use − and + to change it.
  - **Off** turns the room off.
- **− and +** change the target. The change is sent about a second after you stop tapping.

Cards can be dragged to put them in the order you like, within their floor. The arrows on a floor heading move the whole floor up or down. The order is saved.

### Rooms with an air conditioner

If a room has radiators and an air conditioner, and Home Assistant has the two Tado zones in the **same area**, they share one card. A small **flame / snowflake switch** appears beside the status chip. Heat shows the usual controls; Cool shows the AC mode, fan and swing controls. A green dot on the other side means that side is running. See [AC](AC).

## The boiler card

![The boiler card](images/boiler.png)

The boiler sits in the middle with the rooms of the upper floors above it and the rest below. Pipes join them: copper and flowing while a room is calling for heat (thicker the more open its valve is), thin and dashed when it isn't.

- **"Calling for heat" is inferred from the rooms.** Tado CE has no flame sensor, so the card says a room is asking the boiler to run, not that the burner is lit. Hot water doesn't count.
- Each room chip shows its name, the valve percentage when it is heating, and (if you want them) its **current and target temperature**. Click a chip to open the room.
- The number in the boiler is Tado CE's boiler output temperature. A boiler that doesn't report one shows just the flame.
- With all rooms on one floor (a bungalow, say) the boiler sits at the top and the pipes run down.

## A room's own page

![A room page](images/room.png)

Click a card to open it. The back arrow at the top left returns you.

- **The top card:** the temperature, target, a chart and the same controls as the card. The extra **Hold the target for** buttons set how long a manual change lasts: until the next schedule block, 30 minutes, 1 hour, 2 hours, or until changed. **Smart boost** (if Tado CE has it) heats to reach the schedule's target in the time the room needs.
- **Last 24 hours:** one chart of the temperature, the targets, and the heating power as orange bars. For a room with an air conditioner it also shows the AC target and the AC as blue bars.
- **Confidence:** what Tado CE has learned about the room: confidence score, heating rate, thermal inertia and preheat time. See [Confidence](Confidence).
- **Insights for this room**, if Tado CE has any.
- **Comfort and air:** comfort level, mold risk, condensation risk, dew point, wall surface temperature and absolute humidity, where Tado CE reports them.
- **Devices:** each valve or thermostat in the room with its model, firmware, battery and connection state.
- **Room settings:** Early start, which lets Tado start heating ahead of the schedule.

## Settings

The **Settings** button opens a window with these options (shared with the [TRV's](TRVs) page):

| Option | What it does |
| --- | --- |
| Show the hot water card | The hot water cylinder, if Tado CE has one. |
| Show the boiler card | The boiler diagram. |
| Columns wide | Make the boiler card 2, 3 or 4 columns wide. When the page is too narrow for your choice it takes the full width. |
| Room temperatures / Target temperatures | Show each room's current and target temperature on its boiler chip. |

![Rooms settings](images/settings-rooms.png)

**Reset to defaults** puts these back to how a fresh install has them.
