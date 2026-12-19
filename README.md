<p align="center"><img src="docs/images/1.0.0/logo.png" width="208" alt="Pioneer Storage Control"></p>

# Pioneer Storage Control 1.1.7 · Beta

[Deutsch](README.de.md) · [Illustrated guide](docs/GUIDE.md) · [Release notes](CHANGELOG.md) · [Pioneer Train Control](https://github.com/DerDoesewicht/PioneerTrainControl)

**One stock target for three containers. One freight car for several products.** Open `/pst` to check stock across your factory. Set a refill target for each item in each group. PST controls smart splitters and sends idle trains to matching PTC platforms.

[Calculate storage capacity](docs/GUIDE.md#pst-capacity) · [Set up mixed freight](docs/GUIDE.md#pst-mixed) · [Why is my train waiting?](docs/GUIDE.md#pst-departure)

## Three products in one freight car

This train is heading to **Lager 4**. PST has planned **4,200 copper sheets, 1,601 steel pipes and 117 encased industrial beams** for the same car. The German Pioneer Train Control screen shows the loading targets. The car is still empty.

![Three loading targets for wagon 01 in PTC. The second stop is Lager 4.](docs/images/1.1.7/mixed-freight.webp)

1. Save a stock rule for each item at the destination. At the factory, link each smart splitter to its matching rule and select **On order only**. Feed the belts into a shared merger.
2. At the factory, choose **Ctrl + right-click → Load → Select multiple rules → From stock rules**. Select the items and save. At the same wagon position at the destination, choose **Unload → Select multiple rules**. Save the same items and sort them on the outgoing belt.
3. Give an empty train with one leading locomotive a unique name. Leave its timetable empty, switch off self-driving for registration, undock and step out. Choose **/pst → Trains → Join pool**. PST sets both stops and the loading targets for each trip.

A freight car can carry up to **16 item types**. PST checks supply, demand and free slots on the way to pickup. A pool train can switch to an unloading station with more room if it can accept the entire booking.

**New in 1.1.7** · When a partially loaded pool train receives no new solid freight for 30 seconds of game time, PST checks whether it can depart. Active transfers must finish first. Open **Trains** to see the countdown and release status. After a save reload, PST also checks whether PTC still recognises the stop.

![Select Join pool to enrol a train with no timetable.](docs/images/1.0.0/join-pool.png)

Mark a free station without cargo platforms as a standby station. After delivery, the train takes another matching job or heads to a free standby station on the same network.

## When does the warehouse reorder?

Put concrete in a container, put away the build gun and **Ctrl + right-click** the container. Register it in your storage group. Open **/pst → Stock → Stock rule** and choose a target.

| Setting | Example | New order starts |
| --- | --- | ---: |
| Fixed target | Refill to 6,000 units | below 3,000 |
| Container capacity | 24 + 48 + 48 slots at 500 concrete each hold 60,000 units | below 30,000 |

At exactly 50%, no new order starts. An open order continues until the target is covered. PST counts deliveries already booked. Changing the target during a trip keeps existing bookings in place.

![105 registered sites. Three locations in Zentrallager hold 60,000 concrete in total.](docs/images/1.0.0/stock.png)

## Choose where the belt delivers

**Ctrl + right-click** a smart splitter and select a group and item icon. **Up to target** supplies the warehouse whenever it needs stock and has room. **On order only** opens the path to the merger while an order has uncovered demand.

<p align="center"><a href="docs/images/1.0.0/splitter-items.png"><img src="docs/images/1.0.0/splitter-items.png" width="46%" alt="The smart splitter lists items in the selected group with their icons and target amounts."></a> &nbsp; <a href="docs/images/1.0.0/splitter-outputs.png"><img src="docs/images/1.0.0/splitter-outputs.png" width="46%" alt="Modular Frames go to the center. At 1,200 items, Stop belt closes all outputs."></a></p>

To supply two warehouses, choose a second group for the same item. Set both spare filters to **Off** for strict priority. The belt feeds A first, then B. Once both targets are covered, PST can stop the belt or route excess items to a connected overflow belt.

## Terminal, tanks and depot

Unlock the terminal in **HUB Tier 4**, build it under **Special** and press **E** to open it. The `/pst` command and registration shortcut work before the unlock. A linked inlet valve controls tank refills in m³. The **Dimensional Depot** has its own view. Its contents are separate from group stock.

## Requirements

**Satisfactory CL 520140 or later** · **SML `^3.12.1`** · **[Pioneer Train Control 1.6.4](https://github.com/DerDoesewicht/PioneerTrainControl)**

Back up the save and install **PST 1.1.7** on the server and all clients. All dedicated server players can edit without a `Game.ini` entry. An explicit `AllowRemoteChanges=False` blocks guest edits. In locally hosted games, only the host can edit by default.

[Illustrated guide](docs/GUIDE.md) · [Deutsche Anleitung](docs/GUIDE.de.md) · [Changes since 1.0.0](CHANGELOG.md)
