# Pioneer Storage Control 1.1.7 · Guide

[Overview](../README.md) · [Deutsch](GUIDE.de.md)

**1.1.7 Beta** · Back up your save before updating. Install PST 1.1.7 on all clients and the server. You need Satisfactory CL 520140 or later, SML `^3.12.1` and [Pioneer Train Control 1.6.4](https://github.com/DerDoesewicht/PioneerTrainControl).

The mixed freight example uses the German PTC interface. The other screenshots show PST 1.0.0 in English. The text covers newer controls.

- [Quick start](#pst-start)
- [Storage & groups](#pst-stock)
- [Reordering](#pst-rules)
- [Container capacity and empty containers](#pst-capacity)
- [First train trip](#pst-train)
- [Set up mixed freight](#pst-mixed)
- [When a train waits with a partial load](#pst-departure)
- [Standby station](#pst-standby)
- [Three warehouses](#pst-stations)
- [Smart splitter](#pst-splitter)
- [Tanks & valves](#pst-fluids)
- [Depot & stock](#pst-depot)
- [Troubleshooting](#pst-issues)
- [Server & access](#pst-server)

<a name="pst-start"></a>

## Quick start

1. **One warehouse for computers**  
   Put a few computers in a container. Close open menus, put away the build gun, aim at the housing and press Ctrl + right-click.
2. **Register the container**  
   Name it “Computers”. In Group, select Central or create it with “+ New group”. For now, choose “No rule” → “Register”.
3. **Enter one quantity**  
   Open `/pst` → Stock → Stock rule. Set “Refill to” to 1000 and save. The target covers all computers in this group combined.
4. **Check the result**  
   “Groups & rules” shows the saved ID. At 500 items no new order starts. At 499 the group needs 501. Without a source the order stays open.
5. **How do items get here?**  
   For a belt, open “Smart splitter”. For deliveries from a factory, read “First train trip”. You can monitor stock without a train or splitter.

<a href="images/1.0.0/terminal.png"><img width="355" src="images/1.0.0/terminal.png" alt="Press E to open the storage terminal in the factory."></a>

*Press E to open the storage terminal in the factory.*

![Quick start walks you through registering a container and setting a refill target.](images/1.0.0/guide.png)

*Quick start walks you through registering a container and setting a refill target.*

<a name="pst-stock"></a>

## Storage & groups

1. **What belongs together?**  
   One rule covers one item in one group. Three computer containers in Central share a target. Give North and South separate groups if they need independent orders.
2. **Find individual locations**  
   In Stock, search for the item and choose “Expand”. “Details” opens one location. For an empty location, select an item from the list there.
3. **Names and spelling**  
   PST numbers repeated names at registration. Use “Details” → “Rename” to change a name. The location ID and group stay the same.
4. **Correct a group**  
   Press Ctrl + right-click on the building. For a platform, choose the correct side first. Select the group and “Move to group”. The old rule stays in its group. Wait for active deliveries to finish.
5. **Terminal at HUB Tier 4**  
   Unlock Pioneer Storage Control at the HUB. Build the storage terminal under Special and press E. The `/pst` command and Ctrl + right-click work before the unlock.

![105 registered sites. Three locations in Zentrallager hold 60,000 concrete in total.](images/1.0.0/stock.png)

*105 registered sites. Three locations in Zentrallager hold 60,000 concrete in total.*

<a href="images/1.0.0/second-container.png"><img width="355" src="images/1.0.0/second-container.png" alt="Beton 2 uses the existing concrete rule in the Zentrallager group."></a>

*Beton 2 uses the existing concrete rule in the Zentrallager group.*

<a name="pst-rules"></a>

## Reordering

1. **When does an order start?**  
   In simple mode, stock below 50% triggers a refill. With a target of 1000 it starts at 499 or less. An active refill continues past 500 until the target is reached.
2. **Open and in transit**  
   With 499 in stock and 200 computers already booked, 301 are still open if space allows. “In transit” includes reserved items waiting to be loaded.
3. **Set a custom threshold**  
   Open “Advanced”. With minimum 200 and target 1000, the next order starts below 200. A minimum of zero prevents new orders. The maximum triggers a warning. Priority 9 goes first.
4. **Who sends and receives?**  
   Production supplies stock above the reserve. Demand and Reserve receive. Central and Buffer also share surplus above both target and reserve. Overflow never requests a train.
5. **Find a saved rule**  
   After saving, PST filters by the confirmed ID. “Show all rules” clears the filter. “Stock rule” reopens the same rule. Use “Simple” to switch a custom threshold to 50%.

**Concrete example** · A target of 6,000 gives a threshold of 3,000. At exactly 3,000 there is no new order. These images show simple and advanced settings for the same group.

<p align="center"><a href="images/1.0.0/stock-simple.png"><img src="images/1.0.0/stock-simple.png" width="46%" alt="A target of 6,000 concrete triggers a new order below 3,000."></a> &nbsp; <a href="images/1.0.0/stock-advanced.png"><img src="images/1.0.0/stock-advanced.png" width="46%" alt="Concrete has a minimum of 3,000, a target of 6,000 and an upper warning limit of 12,000."></a></p>

![Groups & rules shows quantities, targets and alerts for concrete, computers and iron parts.](images/1.0.0/groups.png)

*Groups & rules shows quantities, targets and alerts for concrete, computers and iron parts.*

<a name="pst-capacity"></a>

## Container capacity and empty containers

Open **/pst → Groups & rules → Edit**. Choose **Fixed target** to keep the same target as you add containers. **Container capacity** calculates a target from the matching containers in that group. Existing fixed targets stay in place until you switch modes and save.

If **Beton** holds 612 Concrete and **Beton 2** and **Beton 3** are empty, PST counts all three containers in the same group. With 24 + 48 + 48 slots holding 500 each, **Groups & rules** shows a **60,000** target and a **30,000** threshold. The empty containers still hold zero items. Labels can be in another language. Existing containers stay registered.

PST checks current contents first and remembers the last single product. For an unassigned empty container, PST compares names within its group, ignoring a final space and number. Conflicting products leave the match unresolved. Automatic matches update after renaming or moving a container.

For a saved rule, open **Edit → Container capacity → Assign empty containers**. Select available containers by ID, name, slots and position. Choose **Back to rule**, check the preview and select **Save changes**. To change a previous assignment, open **Stock → Details** on the empty container and select its item. Platform slots and containers from other groups stay excluded.

| Concrete in storage | Already booked | New order with an empty unloading platform |
| ---: | ---: | --- |
| 30,000 | 0 | Exactly 50%. No new order starts. |
| 29,999 | 0 | 30,001 units to reach the target |
| 24,429 | 1,075 | Another 34,496 units to reach the target |

**During a trip** you can change the target, mode, reserve and priority. A booking remains in place even if the delivery will exceed a lower target. Wait for delivery before deleting the rule or switching to an incompatible role.

Goods on linked PTC unloading platforms cover demand. Platform slots, the Dimensional Depot and items on belts do not increase container capacity. Mixed containers are excluded from capacity mode.

<a name="pst-train"></a>

## First train trip

1. **Load at the factory**  
   Put computers on the loading side of the first PTC freight platform behind the station. Ctrl + right-click → Load. Choose group “Factory” and role “Production”. Check the item and select “Save loading”.
2. **Unload at Central**  
   Connect the first PTC unloading side to the containers with a belt. Ctrl + right-click → Unload. Choose the existing computer rule for Central and “Save unloading”. Factory and destination need different groups.
3. **Enrol a pool train**  
   Park one leading locomotive and an empty freight car on the same network. Give the train a unique name. Leave the timetable empty, disable self-driving, undock and get out. Choose `/pst` → Trains → Join pool → Confirm.
4. **Check the first trip**  
   With a target of 1000, bring group stock below 500. Check demand under Orders. In Trains, the wagon should show the destination and “Platform 1”. Check “Loaded” and “Delivered”.
5. **For a fixed route**  
   Use exactly two stops, factory first and destination second. Clear stop filters and PTC rules before enrolling the train. Choose “Enrol”. Use the pool for changing destinations.

<p align="center"><a href="images/1.0.0/freight-load.png"><img src="images/1.0.0/freight-load.png" width="46%" alt="The loading side of the PTC platform supplies Alclad Aluminum Sheets to the train."></a> &nbsp; <a href="images/1.0.0/freight-advanced.png"><img src="images/1.0.0/freight-advanced.png" width="46%" alt="The production rule at the factory includes reserve and priority settings."></a></p>

![Select Join pool to enrol a train with no timetable.](images/1.0.0/join-pool.png)

*Select Join pool to enrol a train with no timetable.*

<a name="pst-mixed"></a>

## Set up mixed freight

1. Create one rule each for iron plates, iron rods and screws in **Central**. Set **Refill to** for each item. Orders open below half the target and stay active until the target is reached.
2. Install a regular smart splitter on each of the three production belts. Use **Ctrl + right-click**, choose **1 warehouse**, **Central** and the corresponding item. Choose **On order only**. Route **Port A** to a shared merger. Choose **Stop belt** or a connected **Overflow**. Set spare filters to **Off** to keep the route to the merger exclusive.
3. Connect the merger to the PTC freight platform input. Choose **Ctrl + right-click → Load → Select multiple rules → From stock rules**. Pick all three items from Central and choose **Save loading**. PST creates missing production rules with zero reserve. The default source group for a new platform is **Production**. Registered sides keep their original group. Use **Existing sources** to pick your own production rules.
4. At the same wagon position at the receiving station choose **Unload → Select multiple rules**, select the three warehouse rules and choose **Save unloading**. Use **E** to configure a separate smart splitter after the platform. Route plates left, rods straight and screws right to their containers. Add an overflow path if a full output could block the belt.
5. Add an empty train to the pool in **/pst → Trains**. Trains already enrolled can start automatically. A shared trip needs the same pair of stations and the same wagon position. **Trains** lists each item separately under the same wagon number, such as **W1**.

**What fits in the car?** The warehouse orders 200 plates, 90 rods and 50 screws. The factory has 180 plates and 30 rods ready. The train can carry these together. The remaining 20 plates, 60 rods and 50 screws stay open for a later trip.

![Three loading targets for wagon 01 in PTC. The second stop is Lager 4.](images/1.1.7/mixed-freight.webp)

*Another trip to Lager 4. The still-empty car has loading targets of 4,200 copper sheets, 1,601 steel pipes and 117 encased industrial beams. PST creates the item targets for both stops automatically.*

**Up to 16 item types** share the stack slots in a freight car. You can select one group per item on each platform side. On the approach to pickup, PST checks for newly available items while the pool train is empty. Docking locks the selection for this stop. A tank car carries one fluid at a time.

**Existing saves** · Group mode and splitter settings are preserved by default. When switching an existing side to a list, matching group rules start selected. Use **Clear selection** to start over. An empty saved list pauses that side. **Restore group mode** re-enables automatic group routing. Wait until active deliveries finish before changing a reserved side. Back up your save before testing.

<a name="pst-departure"></a>

## When a train waits with a partial load

Keep the train in the pool and leave self-driving on. In **/pst → Trains**, “Check in … s” shows when PST will check for departure. The 30 seconds of game time start when PST detects a partial load. More cargo or reloading the save restarts the countdown. An empty train cannot depart under this partial-load rule.

- **Transfer in progress** means a car is loading, unloading or awaiting a pending transfer. PST checks again once the platform returns to an idle phase.
- **Checking PTC stop** means the loading stop is unconfirmed. PST automatically tries to reconnect the actual stop to the saved trip.
- **Retrying release** means PTC has not confirmed departure. PST retries after five seconds and keeps the reservations in place.
- **Departure requested** means PTC has initiated departure. The amount unloaded at the destination counts towards delivery.

**Example** · The car has 38 encased industrial beams on board. None of the 115 requested steel beams are available. Steel pipes are a separate item. Once the train can depart, it delivers the 38 encased beams. The missing steel beams stay on order.

**Missing items** · The **Trains** tab shows loading stock for each booked item and up to four additional products with reasons for their exclusion. Check open orders, the factory reserve, the rules at both stops and room at the destination. Products arriving after docking can join the next trip.

If PTC loses the stop confirmation after a save reload, PST checks the train, cargo, timetable and both PTC rules. Keep self-driving on and leave the driver's seat empty. Normally, the stop releases automatically.

<a name="pst-standby"></a>

## Standby station

1. **Build a free siding**  
   On the same rail network, put a regular or PTC station on a siding long enough for the train. Empty platforms are allowed. Keep cargo platforms and scheduled stops off the siding.
2. **Mark the station**  
   Aim at the station building. Press Ctrl + right-click → “Mark as standby station”. Alternatively, use `/pst` → + Register → Mark → Confirm.
3. **After unloading**  
   A pool train takes another matching order first. Otherwise it heads to a free standby station. Each station holds one train. Without a free siding, the train may stay at its destination.
4. **The train keeps running**  
   In Trains, check the wagon’s destination group. Look up its ID in Groups & rules. An empty platform in a separate group can keep ordering even when the containers are full.

<a href="images/1.0.0/standby.png"><img width="355" src="images/1.0.0/standby.png" alt="The standby station is already marked. The button removes only the mark."></a>

*The standby station is already marked. The button removes only the mark.*

![Testzug is in the train pool and waiting at its standby station for another order.](images/1.0.0/trains.png)

*Testzug is in the train pool and waiting at its standby station for another order.*

<a name="pst-stations"></a>

## Three warehouses

### One warehouse with several unloading stations

Register each **unloading side** with the same warehouse rules at the matching wagon positions. A pool train serves one destination per trip. At equal priority PST compares the cargo that fits, measured in stack equivalents. Ties favour more item entries and then more free slots. Fixed routes keep their timetable. Stock on all assigned unloading sides counts towards the shared demand.

**Destination changed** in **/pst → Trains** identifies a new unloading station. About every five seconds PST checks for free platforms with more empty slots on the same rail network. The full booking must fit under the same warehouse rules at the same car positions. Make sure your tracks and signals allow the train to reach every alternative from its direction of travel.

A dry freight pool train may switch once on the way to pickup and once after loading. If the load no longer fits, it can divert again. Docking, manual control, fixed routes and tank trips keep the current destination.

### Separate groups with individual priorities

1. **Position determines the wagon**  
   Count from the locomotive. Put an empty platform in position 1 and a PTC freight platform for concrete in position 2. Use the same arrangement at the factory and every destination. The train needs two wagons.
2. **Give each destination a group**  
   Register the loading side as “Concrete plant”. Assign each unloading side and its containers to a destination group such as North, South or West. Set each target to 3000.
3. **Which destination wins?**  
   North has 400 items and priority 9. South has 200 and priority 5. West has 1600 and no active order. If both trips are possible, wagon 2 goes to North first. A trip serves one station pair.
4. **One shared target**  
   One shared group counts 400 + 200 + 1600 as 2200. With target 3000 and no active order, no trip starts because 2200 is above 1500. Group membership determines demand. PST does not trace belts.

<a name="pst-splitter"></a>

## Smart splitter

1. **Connect one warehouse**  
   Aim at the smart splitter and press Ctrl + right-click. Choose a group such as Central. If several items match, click the item icon. Check output A facing downstream and select “Enable control”.
2. **Item or group missing**  
   PST lists saved stock rules for solid items. If an item is missing, save its refill target under Stock → Stock rule, then reopen the splitter. Search by group or item. A is preselected when only one rule matches.
3. **Why does E show “None” three times?**  
   “Stop belt” closes all outputs when the target is covered or space runs out. E shows active filters. Ctrl + right-click shows the saved destinations. To change a linked destination, choose “Disconnect control” and reopen the splitter.
4. **Keep moving when full**  
   For frames on the right belt, select A → Right, then “Overflow” at the top and “At target” → Center. Connect the center belt. Choose “Save filters”. For a new splitter choose “Enable control”.
5. **A jam before the target**  
   The lower filters apply during delivery. Overflow handles a jam. Other takes items without their own filter, Any accepts everything and Off blocks the port. In **Up to target** mode the splitter checks the target, free space and booked stock independently of the 50% reorder point. **On order only** opens the path to the merger while demand is uncovered. Items already on the belt can still arrive.
6. **A first, then B, then overflow**  
   With “2 warehouses”, B only offers other groups for the same item. A unique match is selected automatically. Click a card to change it. Check the belts and keep both spare filters Off for strict priority. The third output handles overflow.

**Example** · Open Zentrallager to see the items with saved solid stock rules. Click the icon and check the target. In two-warehouse mode, A and B track stock separately.

<p align="center"><a href="images/1.0.0/splitter-items.png"><img src="images/1.0.0/splitter-items.png" width="46%" alt="The smart splitter lists items in the selected group with their icons and target amounts."></a> &nbsp; <a href="images/1.0.0/splitter-outputs.png"><img src="images/1.0.0/splitter-outputs.png" width="46%" alt="Modular Frames go to the center. At 1,200 items, Stop belt closes all outputs."></a></p>

![Distribution shows that the Computerwerk splitter has stopped the belt.](images/1.0.0/distribution.png)

*Distribution shows that the Computerwerk splitter has stopped the belt.*

<a name="pst-fluids"></a>

## Tanks & valves

1. **Register a tank**  
   Register a tank with Ctrl + right-click. Choose a group for this fluid. Enter quantities in m³ with up to three decimal places. Each tank holds one liquid or gas at a time.
2. **Control the inlet**  
   Open the inlet valve or adjustable pump. Aim at it and choose `/pst` → + Register. Enter the fluid rule ID and enable control. The minimum must be greater than zero.
3. **When does the valve open?**  
   With target 100 m³ and minimum 50 m³, the valve opens below 50 m³ and closes at the target. Booked deliveries count. If nothing flows, also check the pipe connection.
4. **A tanker stays empty**  
   Use PTC fluid platforms at matching positions. Demand, available supply, stock on the loading side and room at the destination must all cover a full wagon.

<a name="pst-depot"></a>

## Depot & stock

1. **Where are the computers?**  
   Open `/pst` → Depot and search for “Computer”. You see the shared stock, limit and free space. There is no need to register an uploader.
2. **Read the purple line**  
   Stock, Groups & rules and Orders show the same depot value for each item. Count it only once. PST does not add it to any group’s stock.
3. **Why does the group keep ordering?**  
   An uploader can transfer incoming items straight to the depot. Compare both readings. The active order uses the stock of the registered group.
4. **Fill level and trend**  
   “Δ” shows the net change per minute. Allow at least ten seconds for the first reading. Mixed containers depend on empty slots and partially filled stacks.

![The Dimensional Depot lists quantity, limit and free space for each item.](images/1.0.0/depot.png)

*The Dimensional Depot lists quantity, limit and free space for each item.*

<a name="pst-issues"></a>

## Troubleshooting

1. **No target**  
   Close the menu and put the build gun away. Aim at the housing from within 30 m. Does E open the right building? Close it and press Ctrl + right-click without Shift or Alt.
2. **Rule missing or showing zero**  
   Clear search and show all rules. Check the group, item and rule ID. “New rule” is a draft. Open an existing rule with Edit. If another player changed the data, reopen the selection.
3. **No rail supply**  
   Check the separate factory group. Does it have a production rule for the same item and stock above its reserve? Is the cargo on the loading side? A splitter alone cannot supply a train.
4. **No matching route**  
   Check the wagon position at both stations, platform type and room at the destination. Then check the rail network. For “Check route”, verify station direction, signals and power.
5. **Belt stopped or manually changed**  
   For a stopped belt, check the top overflow setting in Smart splitter. After a manual change, inspect filters with E and reconnect if needed. Disconnecting preserves manual filter edits.

![An order for 1,200 Modular Frames has no rail supply. Belt routing still works independently.](images/1.0.0/orders.png)

*An order for 1,200 Modular Frames has no rail supply. Belt routing still works independently.*

<a name="pst-server"></a>

## Server & access

1. **Start without configuration**  
   Since PST 0.12.10, all players on a dedicated server can edit storage, splitters and trains without a Game.ini entry. Spawn in the world and open `/pst`. Look for “Editing enabled” at the top.
2. **Read only**  
   Reopen `/pst` after spawning. Check that the server and every PC run the same PST version and Pioneer Train Control 1.6.4. In a locally hosted game, only the host can edit by default.
3. **Existing server setting**  
   You can leave an existing AllowRemoteChanges=True under [PioneerStorageControl] in Game.ini. AllowRemoteChanges=False blocks guest edits even on a dedicated server. The mod leaves this setting untouched.
4. **Verify changes together**  
   Save a rule. Have a second player open the same ID in Groups & rules. Check that group, target and ID still match after saving and reloading the world.
