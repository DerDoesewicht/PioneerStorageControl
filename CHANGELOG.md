# Pioneer Storage Control · Changelog / Änderungen

[English guide](docs/GUIDE.md) · [Deutsche Anleitung](docs/GUIDE.de.md)

## 1.1.7 · Beta

### Deutsch

- Ein teilweise beladener Poolzug prüft nach 30 Sekunden ohne neue Ware die Abfahrt. PST erkennt Wartephasen auch dann, wenn die Plattform noch den allgemeinen Ladestatus meldet. Während eines Transfers wartet der Zug weiter.
- Fehlt nach dem Laden der Welt die Bestätigung des PTC-Halts, prüft PST Zug, Ladung, Fahrplan und beide Regeln. PST kann den Halt erneut zuordnen und die Freigabe anfordern.
- Unter „Züge“ siehst du die Zeit bis zur Prüfung, laufende Transfers und den Stand der Freigabe.

### English

- A partially loaded pool train checks for departure after 30 seconds without new cargo. PST recognizes idle phases even when the platform still reports its general loading flag. Active transfers must finish first.
- If PTC lost the stop confirmation after a save reload, PST verifies the train, cargo, timetable and both rules before reconnecting the stop and requesting departure.
- Trains shows the countdown, pending transfers and departure status.

## 1.1.6 · Test

### Deutsch

- Leere Poolzüge prüfen vor dem Andocken neu eingetroffene Artikel für Mischladungen. PST aktualisiert Beladen und Entladen zusammen. Fehlende Ware kann einer anderen passenden Sorte Platz machen.
- Unter „Züge“ stehen die aktuellen Mengen der Beladeseite und Hinweise zu weiteren Artikeln, die im Auftrag fehlen.
- Am bestätigten Ladehalt kann PST veraltete Zähler mit dem Wageninhalt abgleichen. Eine geprüfte Änderung der PTC-Lademengen gilt für die laufende Fahrt. Der nächste Auftrag wird neu berechnet.

### English

- Empty pool trains check mixed loads for newly available items before docking. PST updates both stops and can replace missing goods with eligible cargo.
- Trains shows current loading stock and explains why other products on the platform are missing from the order.
- At a verified loading stop PST can reconcile stale counts with the actual cargo. Validated PTC quantity edits apply to this trip only. PST plans the next order afresh.

## 1.1.5 · Test

### Deutsch

- PST prüft gespeicherte Pausen im Zugpool erneut, sobald die Automatik aktiv und der Fahrersitz frei ist. Die Anzeige unterscheidet den Fahrer, die ausgeschaltete Automatik und die Auftragsprüfung.
- Beim Entladen zählt die tatsächliche Menge der gebuchten Artikel. Auch nach einem Wechsel des Zielbahnhofs oder einem erneuten Laden der Welt bleibt das ursprüngliche PTC-Ladeziel separat erhalten.
- Ein teilweise beladener Poolzug kann nach 30 Sekunden ohne Fortschritt abfahren, sobald kein zugewiesener Wagen mehr beladen wird. Eine weitere Fahrt kann die fehlende Menge liefern.

### English

- PST rechecks saved pool freight pauses when self-driving is on and the driver has left. Separate messages identify a driver, disabled self-driving and a pending check.
- The actual quantity of booked cargo counts towards delivery. PST keeps the original PTC pickup target separately across destination switches and save reloads.
- A partly loaded pool train can leave after 30 seconds without progress once all assigned transfers have stopped. Another trip can deliver missing items.

## 1.1.4 · Test

### Deutsch

- PST prüft pausierte Frachtaufträge im Zugpool automatisch. Leere Wagen können vor dem Andocken grössere Ladeziele erhalten, wenn Angebot, Bedarf und Platz es zulassen.
- Auch wenn zwischen zwei Messungen eine komplette Ladung in den Wagen gelangt, kann PST sie noch der passenden Buchung zuordnen. Bereits gebuchte Ware zählt einmal.
- Die Zugansicht zeigt bei pausierten Aufträgen den Grund, die gebuchte Menge und den messbaren Inhalt im Wagen.
- Fahrten unter manueller Kontrolle und geänderte PTC-Regeln bleiben geschützt.

### English

- PST rechecks paused pool freight trips automatically. Empty cars can receive higher targets before docking if supply, demand and space allow.
- If the train receives its entire load between samples, PST can still match the cargo to its booking. Reserved goods count once.
- Paused trips show the reason, booked quantities and available live cargo readings in Trains.
- Manual control and edited PTC rules are respected.

## 1.1.3 · Test

### Deutsch

- Bei gleicher Priorität vergleicht der Zugpool die mögliche Gesamtladung über alle passenden Bahnhofspaare.
- Poolzüge mit Stückgut können unterwegs zu einer Entladestation mit mehr Platz wechseln. Der neue Bahnhof muss die gesamte gebuchte Ladung annehmen können.
- Auf der Anfahrt kann PST die Mengen bereits gebuchter Waren bis zum Andocken erhöhen. Reserve, Bedarf und freie Plätze bleiben berücksichtigt.
- Unter „Züge“ stehen pro Artikel Angebot, Bedarf und Platz am Ziel zum Zeitpunkt der Buchung.

### English

- At equal priority the train pool compares feasible loads across matching station pairs.
- Pool trains carrying solid freight can switch to an unloading station with more free slots if it can take the entire booking.
- PST can increase quantities of booked items on the way to pickup, respecting reserves, demand and shared slots. Docking locks the quantities.
- Each item in Trains shows available supply, demand and space at the destination when booked.

## 1.1.2 · Test

### Deutsch

- Leere, nummerierte Container übernehmen die eindeutige Artikelzuordnung gleich benannter Container ihrer Gruppe. Bereits bekannte Inhalte haben Vorrang.
- In der Regel kannst du mehrere freie Container auswählen und die neue Kapazität vor dem Speichern prüfen.
- Beim Erfassen bleibt der gewählte Artikel eines leeren Containers gespeichert. Die englische Anzeige verwendet jetzt „1 container“.

### English

- Empty numbered containers inherit the matching item within their group when the association is unambiguous. Known contents take precedence.
- Assign several unclaimed containers directly from a rule and check the new capacity before saving.
- Registering an empty container with an item now remembers that selection. The English display uses “1 container” for a single site.

## 1.1.1 · Test

### Deutsch

- **Containerkapazität** berechnet das Ziel pro Gruppe und Artikel und bestellt unter 50 % nach. Bestehende Regeln behalten ihre feste Menge. Die Vorschau zeigt die Zahl der Container, das Ziel und die Schwelle.
- PST merkt sich den Artikel in leeren Containern. Die PTC-Entladeseite deckt Bedarf, ohne die Lagerkapazität zu erhöhen.
- **Regeln während der Fahrt** lassen sich ändern. PST übernimmt neue Werte für den offenen Bedarf und behält bestehende Buchungen bei. Die Anleitung erklärt die Berechnung mit drei Containern.

### English

- **Container capacity** sets the target for each group and item and reorders below 50%. Existing fixed targets are preserved. The preview shows the count, target and threshold.
- Empty containers remember their product. Items at the PTC unloading side cover demand without increasing storage capacity.
- **Edit rules during a trip** to adjust open demand while keeping bookings intact. The guide includes a worked example with three containers.

## 1.1.0 · Test

### Deutsch

- Pro PTC-Plattform lassen sich für Beladen und Entladen getrennt mehrere Regeln auswählen. Aus Lagerregeln können Produktionsregeln entstehen.
- Ein Güterwagen nimmt bis zu 16 passende Artikel mit. Fehlende Artikel warten auf eine spätere Fahrt. PST prüft Stapelplätze und zählt die Wagen und die Artikelmengen getrennt.
- Smart Splitter geben mit **Nur bei Auftrag** den Ausgang zum Merger frei, solange ein offener Bedarf besteht. Stopp und Überlauf bleiben wählbar.
- Die Anleitung zeigt den Aufbau für drei Produkte. Sichere den Spielstand und aktualisiere Server und Clients gemeinsam. Bestehende Seiten bleiben bis zur Auswahl im Gruppenmodus.

### English

- Each PTC platform supports independent multi-select lists for loading and unloading. Create production rules from warehouse rules.
- A wagon carries up to 16 eligible item types together. Missing items can follow on the next trip. PST checks shared stack space and counts wagons separately from item quantities.
- **On order only** opens each smart splitter feed to the merger while there is uncovered demand. Choose between stopping the belt and routing overflow.
- The guide covers three production lines. Back up the save and update the server and all clients together. Existing sides keep group mode until explicitly changed.

---

## 1.0.1 · Test

### Deutsch

**Zugdiagnose** · Wenn ein Auftrag wartet, zeigt **Züge** beim freien Poolzug die betroffene Regel und den Grund. Bei nur einem angemeldeten Zug erscheint der Hinweis auch im offenen Auftrag mit Angebot. Fahrregeln und Speicherformat bleiben gleich.

**Entladeseite fehlt** · Ziele am Lagerbahnhof auf die PTC-Frachtplattform. Wähle **Strg + Rechtsklick → Entladen → bestehende Gruppe und Artikel → Entladen speichern**. Wurde die Seite schon einer anderen Gruppe zugeordnet, verwende **Gruppe wechseln**. Wähle am Werk die Beladeseite an derselben Wagenposition. Die Ladeplattform braucht mindestens einen passenden Artikel und die Entladeseite Platz. PST prüft die Fahrt ungefähr alle fünf Spielsekunden erneut.

### English

**Train diagnostics** · If an order is waiting, **Trains** shows the affected rule and the reason next to the idle pool train. When only one train is enrolled, the hint also appears on the open order with supply. Dispatch rules and the save format stay the same.

**Missing unloading side** · Aim at the PTC freight platform at the warehouse station. Select **Ctrl + right-click → Unload → existing group and item → Save unloading**. If this side is already registered in another group, choose **Move to group**. Register the loading side at the factory at the same wagon position. The loading side needs at least one matching solid item and the unloading side needs room. PST checks again roughly every five seconds of game time.

---

## 1.0.0

### Deutsch

- **Bestände** fasst gleiche Artikel einer Gruppe zusammen. Klappe die Zeile auf, um einzelne Container zu prüfen oder umzubenennen. Das Dimensionale Depot hat eine eigene Anzeige.
- **Auffüllen bis** startet unter der Hälfte des Ziels eine Nachbestellung. Bereits reservierte Lieferungen zählen mit. Unter **Erweitert** lassen sich Minimum, Maximum, Reserve, Priorität und Rolle ändern.
- **Smart Splitter** wählst du über die Lagergruppe und das Artikelbild aus. Du kannst ein zweites Ziel für denselben Artikel ergänzen und zwischen Bandstopp und Überlauf wählen.
- **Zugpool** schickt freie Züge zu passenden PTC-Plattformen. Nach der Lieferung übernehmen sie einen Folgeauftrag oder fahren zu einem freien Wartebahnhof.
- **Mehrspieler** erlaubt allen Spielern auf dedizierten Servern standardmässig Änderungen. Ein ausdrücklich gesetztes `AllowRemoteChanges=False` bleibt wirksam.
- **Bedienung** ersetzt das Gruppensymbol durch + und −. Die Anleitung öffnet das Kapitel zum aktuellen Tab.

Für den Wechsel von 0.12.13 bleiben die gespeicherten Zuordnungen erhalten. Sichere den Spielstand und aktualisiere alle Clients und den Server auf 1.0.0.

### English

- **Stock** groups matching items by warehouse group. Expand a row to inspect or rename individual containers. The Dimensional Depot has a separate view.
- **Refill to** opens an order below half the target and counts reserved deliveries. Use **Advanced** to set a minimum, maximum, reserve, priority and role.
- **Smart splitters** use storage groups and item icons. Choose a second destination for the same item, then decide whether to stop the belt or route overflow.
- **Train pool** dispatches idle trains to matching PTC platforms. After unloading, trains can take another job or head to a free standby station.
- **Multiplayer** enables editing for all dedicated server players by default. An explicit `AllowRemoteChanges=False` still blocks guest edits.
- **Interface** uses + and − on the group selector. The guide opens at the chapter for the current tab.

Upgrading from 0.12.13 keeps existing assignments. Back up the save and update the server and all clients to 1.0.0.
