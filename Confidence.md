# Confidence

Tado CE learns how each heating room behaves from its completed heating cycles: how long the room takes to start responding, and how quickly it then warms. The Confidence tab shows what it has learned, room by room.

![The Confidence tab](images/confidence.png)

## How the confidence score works

The explanation is a box at the top, collapsed to a heading. Click it to open.

The confidence score says how far the learned numbers can be trusted for preheat estimates:

- **Up to 60% from experience:** 10% for each completed heating cycle, reaching the cap at 6 cycles.
- **Up to 40% from consistency:** awarded when the cycles give similar heating-rate and inertia results. Very uneven cycles score nothing here.

A room stuck at 60% has plenty of cycles but inconsistent ones, often from open doors or windows, a changing outside temperature, or interrupted heating. Tado CE's own documentation suggests waiting for 70% or more before trusting its preheat times.

## A room's card

Each heating room has a card, two to a row on a wide screen and one on a phone:

- A **ring** with the score, green from 70%, amber from 40% and red below.
- The **room name** and how many heating cycles Tado CE has analysed.
- **Heating rate:** how fast the room warms while heating (°C per hour).
- **Inertia:** the delay before the room responds to heat (minutes).
- **Preheat:** the learned lead time for the next target (minutes).
- **Schedule dev.:** how far the room is from its usual temperature at this time of day.

Click a card to open the room's page. Rooms without data show a dash for the figures they lack.

## Home insights

Under the cards, if Tado CE has its *Home Insights* sensor, are the whole-home insights:

- A **summary**, and the **top priority** as a coloured chip.
- **Actions needed**, **Ongoing** and **Whole house** lists. Each insight begins with its priority (Critical, High, Medium or Low), coloured to match.

The **Insights** chip on the Rooms tab counts the open insights and brings you here.

## Getting the figures to show

The score and the four figures come from Tado CE sensors that are **disabled by default**: *Confidence*, *Heating Rate*, *Thermal Inertia* and *Preheat Time* (and *Schedule Deviation* with Smart Comfort). Enable them in Tado CE and the figures appear. Anything missing is simply left out.

Air conditioning zones are not on this page, because Tado CE doesn't learn heating cycles for them.

## Notes

- This page has no settings.
