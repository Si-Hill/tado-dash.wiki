# Analytics

Pick a room and a period, and Analytics shows how it has behaved: a chart with its temperature, targets and heating, and up to 18 figures above it.

![The Analytics tab](images/analytics.png)

## Choosing what to look at

- **The room.** The pills at the top are grouped by floor (the small house icon with an arrow marks the floor). On a phone they become a dropdown, with the rooms listed under their floor.
- **The period.** **6 h**, **24 h**, **3 d** or **7 d** at the top right. The selected one is orange.
- **Settings** (top right) chooses which figures show and in what colour. See [below](#settings).

## The figures

The figures are above the chart. Each is a small box with an icon, a name and a value. Boxes only appear when Tado CE reports what they need. A few are coloured by what the value means (for example, green for a comfortable humidity, red for a high mold risk), and you can choose a colour for each in Settings.

**Over the period you chose**

| Figure | What it is |
| --- | --- |
| Lowest, Highest, Average | The room's temperature. |
| Lowest, Highest, Average humidity | Coloured by where they fall against the comfortable 40–60% range. |
| Heating on | Hours the room was heating (or the AC running). |
| Within 0.5° of target | The share of the time the room was within half a degree of its target. |

**As it is now** (these describe the room today, not the period you chose)

| Figure | What it is |
| --- | --- |
| Mold risk | Critical, High, Medium, Low or None, from how close the walls are to the dew point. |
| Mold risk indicator | The relative humidity at the wall surface. Mold grows above about 70–80%. |
| Comfort level | How the room feels, for example *Comfortable* or *Cool Dry*. |
| Absolute humidity | The water in the air, in g/m³. |
| Condensation risk | How likely water is to condense on the walls and windows. |
| Dew point | Surfaces colder than this collect condensation. |
| Heating rate | How fast the room warms while heating, in °C per hour. |
| Thermal inertia | The delay before the room responds to heat. |
| Preheat time | The learned lead time for the next target. |
| Schedule deviation | How far the room is from its usual temperature at this time of day. |

The air and comfort figures, and the last four, come from Tado CE sensors that may be disabled by default. Enable them in Tado CE to see them.

- **Reorder** the boxes by dragging them (with a mouse). The order is the same for every room, and is saved.
- **Click a box** to copy the ID of the entity it comes from. For figures worked out over a period (such as Lowest), that is the room's temperature sensor.
- **Fitting the page.** The boxes go on one line when there is room for all of them, and otherwise on as few lines as fit, with the same number on each. On a phone each box is one line with a short name.

## The chart

- **Temperature** with a soft curve, and the room's target as a dashed line. For a room with an air conditioner both targets are shown, and the heating and AC power as orange and blue bars on the right-hand scale (0–100%).
- **Outside temperature**, if Tado CE reports it.
- **Humidity**, with the comfortable 40–60% band marked.

Hover or touch the chart to read the values at that time.

## Settings

![Analytics settings](images/settings-analytics.png)

The window lists every figure A to Z within its group, reported or not. Figures Tado CE doesn't report are greyed out and say *Not reported*.

- The switch shows or hides a figure.
- The colour dot opens the colours the figures already use: blue, orange, teal, green, amber, red, purple, pale blue and grey. **Auto** uses the colour that fits the value.
- **Reset to defaults** shows every figure, in its normal order and colours.
