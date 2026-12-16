<p align="center"><img src="docs/images/1.0.0/logo.png" width="208" alt="Pioneer Storage Control"></p>

# Pioneer Storage Control 1.0.0

[Deutsch](README.de.md) · [Illustrated guide](docs/GUIDE.md) · [Release notes](CHANGELOG.md) · [Pioneer Train Control](https://github.com/DerDoesewicht/PioneerTrainControl)

**How much concrete is left in the central warehouse?** In this factory, three containers hold 60,000 concrete. Open `/pst`, search for concrete and expand the row to see where there’s room and how fast the stock is changing.

![105 registered sites. Three locations in Zentrallager hold 60,000 concrete in total.](docs/images/1.0.0/stock.png)

## Set up your first warehouse

1. Put concrete in a container. Put away the build gun and **Ctrl + right-click** the container.
2. Name it, choose the **Central** group and select **Register**. You can reuse the same name for other containers in the group. PST adds a number.
3. Open **Stock → Stock rule** and set **Refill to** to **6,000**. All concrete containers in that group share this target.

| On hand | Already booked | What happens with a target of 6,000? |
| ---: | ---: | --- |
| 3,000 | 0 | Exactly 50%. No new order starts. |
| 2,999 | 0 | PST requests 3,001 more if space allows. |
| 2,999 | 1,000 | Another 2,001 are still needed. |

An open order stays active until the target is reached. Choose **Advanced** to set your own reorder point. The maximum is a warning threshold.

## Choose where the belt delivers

**Ctrl + right-click** a regular smart splitter. Choose a destination group and, if several items match, click an item icon. There is no rule ID to type. If an item is missing, save its stock rule and reopen the splitter.

<p align="center"><a href="docs/images/1.0.0/splitter-items.png"><img src="docs/images/1.0.0/splitter-items.png" width="46%" alt="The smart splitter lists items in the selected group with their icons and target amounts."></a> &nbsp; <a href="docs/images/1.0.0/splitter-outputs.png"><img src="docs/images/1.0.0/splitter-outputs.png" width="46%" alt="Modular Frames go to the center. At 1,200 items, Stop belt closes all outputs."></a></p>

The left screen shows item search. The right screen shows a splitter set up for Modular Frames. **Stop belt** closes every output at the target. Choose **Overflow** to keep excess items moving on another belt.

To feed two warehouses, choose a second group for the same item. Set both spare filters to **Off** for strict priority. The belt then feeds A first, B next and overflow last. Check the connected belts and select **Enable control**.

## Dispatch an idle train

- **At the factory**, register the loading side of a PTC platform with a **Production** rule.
- **At the destination**, register the unloading side at the same wagon position and choose the existing stock rule. Pickup and delivery need different groups.
- **In the train pool**, register a uniquely named train with one leading locomotive, empty wagons and no timetable stops. Switch off self-driving, undock and step out. Choose **Trains → Join pool**.

![Select Join pool to enrol a train with no timetable.](docs/images/1.0.0/join-pool.png)

Mark an unused station without cargo platforms as a standby station. After unloading, a pool train with no further job heads for a free standby station on the same network. **No rail supply** means no other group currently offers that item for pickup.

## Terminal, tanks and depot

Unlock the terminal in **HUB Tier 4**, build it under **Special** and press **E** to open it. Chat command `/pst` and the registration shortcut work before the unlock.

PST measures tanks in m³. A linked inlet valve opens below the minimum and closes at the target. The **Depot** tab shows global Dimensional Depot stock separately. It does not count towards group refill targets.

## Requirements

**Satisfactory CL 520140 or later** · **SML `^3.12.1`** · **[Pioneer Train Control 1.6.4](https://github.com/DerDoesewicht/PioneerTrainControl)**

Use **Pioneer Storage Control 1.0.0** on all clients and the server. Dedicated server players can edit without a `Game.ini` entry. An explicit `AllowRemoteChanges=False` blocks guest edits. In a locally hosted game, only the host can edit by default.

[Open the illustrated guide](docs/GUIDE.md) · [Deutsche Anleitung](docs/GUIDE.de.md)
