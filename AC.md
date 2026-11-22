# AC

> **Beta.** The AC support is built from Tado CE's source code and has not been tried on real air conditioning hardware. If you have an AC, please tell us how it goes by opening an [issue](https://github.com/Si-Hill/tado-dash/issues).

The AC tab only appears when Tado CE has an **air conditioning zone**. It shows one card per unit.

![The AC tab](images/ac.png)

## The chips

**Units** is how many air conditioners there are, and **Running** is how many are cooling, heating, drying or running the fan now. **Compact** (top right) makes the cards smaller.

## An AC card

![An air conditioner](images/ac-unit.png)

- **The unit** is drawn as a wall-mounted air conditioner. When it runs, air streams out in the mode's colour: **blue** to cool, **orange** to heat, **droplets** to dry, **grey** for the fan alone. The streams are faster the higher the fan is set (fewer, slower streams on a low fan). The flap is at the swing position, or sweeps up and down when swing is on auto. The display shows the target temperature, or the mode's name when drying or on fan only. When the unit is off the drawing is still. Click it to open Home Assistant's history for the unit.
- **Room, Target and Humidity** tiles.
- **Mode buttons:** Cool, Heat, Dry, Fan and Auto. Only the modes your unit supports are listed.
- **Fan and swing dropdowns:** the fan speed, the vertical swing and (if your unit has it) the horizontal swing. The choices come from what your unit reports it can do.
- **Schedule, Manual and Off**, and **− and +** to change the target, as on the Rooms cards.
- **The status chip** says what it is doing: *Cooling* (blue), *Heating* (orange), *Drying*, *Fan*, *Standby* or *Off*.

## Air conditioning on the room cards and room pages

A room with both radiators and an air conditioner is two zones in Tado. If Home Assistant has the two in the **same area**, Tado Dash joins them into one room card on the [Rooms](Rooms) page, with a **flame / snowflake switch** to choose which controls you see:

- **Heat** shows the radiators' controls, and **Cool** shows the AC's mode, fan, swing and target controls.
- A green dot on the other side means that side is running.
- The card chooses the side that is running, then remembers the side you pick.
- The room's temperature, humidity and chart stay the same on both sides. The target, status, schedule and buttons follow the side you are on.
- On the room page the same switch is in the top card, and the *Last 24 hours* chart shows both zones: orange bars for the heating and blue bars for the AC.

If your AC and heating zones don't pair, check that both are in the same area in Home Assistant (**Settings → Areas**).

## Notes

- Tado reports the AC as either on or off, so *Cooling* means "on in cool mode".
- The hold timers on the room page, and the Manual button, use Tado CE's timer service. Whether they behave on an AC unit hasn't been confirmed.
- Tado Dash has no AC settings. The Compact button is the only option, and the AC figures on Analytics are chosen in [Analytics](Analytics) settings.
