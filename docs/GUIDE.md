# Pioneer Storage Control 1.0.0 · Guide

[Overview](../README.md) · [Deutsch](GUIDE.de.md)

The screenshots use the English interface. You choose your own group names. Select any image to view it at full size.

- [Quick start](#pst-start)
- [Storage & groups](#pst-stock)
- [Reordering](#pst-rules)
- [First train trip](#pst-train)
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
   The lower filters apply during delivery. Overflow handles a jam. Other takes items without their own filter, Any accepts everything and Off blocks the port. The splitter checks target, room and booked stock independently of the 50% reorder point.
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
