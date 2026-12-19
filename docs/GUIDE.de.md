# Pioneer Storage Control 1.1.7 · Anleitung

[Zur Übersicht](../README.de.md) · [English](GUIDE.md)

**1.1.7 Beta** · Sichere vor dem Update deinen Spielstand. Installiere PST 1.1.7 auf allen Clients und dem Server. Du brauchst Satisfactory ab CL 520140, SML `^3.12.1` und [Pioneer Train Control 1.6.4](https://github.com/DerDoesewicht/PioneerTrainControl).

Das Beispiel zur Mischladung zeigt PTC auf Deutsch. Die übrigen Bilder stammen aus PST 1.0.0 auf Englisch. Neuere Schaltflächen sind im Text beschrieben.

- [Schnellstart](#pst-start)
- [Lager & Gruppen](#pst-stock)
- [Nachbestellen](#pst-rules)
- [Containerkapazität und leere Container](#pst-capacity)
- [Erste Zugfahrt](#pst-train)
- [Mischladung einrichten](#pst-mixed)
- [Wenn ein Zug mit Teilladung wartet](#pst-departure)
- [Wartebahnhof](#pst-standby)
- [Drei Lagerbahnhöfe](#pst-stations)
- [Smart Splitter](#pst-splitter)
- [Tanks & Ventile](#pst-fluids)
- [Depot & Bestände](#pst-depot)
- [Fehlersuche](#pst-issues)
- [Server & Rechte](#pst-server)

<a name="pst-start"></a>

## Schnellstart

1. **Ein Lager für Computer**  
   Lege ein paar Computer in einen Container. Schliesse alle Menüs, stecke das Bauwerkzeug weg und ziele auf das Gehäuse. Drücke Strg + Rechtsklick.
2. **Container erfassen**  
   Nenne ihn „Computer“. Wähle unter „Gruppe“ das Zentrallager oder erstelle es über „+ Neue Gruppe“. Für den Einstieg genügt „Ohne Regel“ → „Erfassen“.
3. **Nur eine Menge eingeben**  
   Öffne `/pst` → Bestände → Lagerregel. Gib bei „Auffüllen bis“ 1000 ein und speichere. Das Ziel gilt für alle Computer dieser Gruppe zusammen.
4. **Das Ergebnis prüfen**  
   „Gruppen & Regeln“ zeigt die gespeicherte ID. Bei 500 Stück startet kein neuer Auftrag. Bei 499 fehlen 501 bis zum Ziel. Ohne Quelle bleibt die Bestellung offen.
5. **Wie kommt die Ware an?**  
   Für ein Förderband öffne „Smart Splitter“. Für den Transport vom Werk lies „Erste Zugfahrt“. Du kannst den Bestand auch ohne Zug oder Splitter überwachen.

<a href="images/1.0.0/terminal.png"><img width="355" src="images/1.0.0/terminal.png" alt="Das Lagerterminal im Spiel lässt sich mit E öffnen."></a>

*Das Lagerterminal im Spiel lässt sich mit E öffnen.*

![Der Schnellstart zeigt den Weg vom ersten Container bis zur Nachbestellung.](images/1.0.0/guide.png)

*Der Schnellstart zeigt den Weg vom ersten Container bis zur Nachbestellung.*

<a name="pst-stock"></a>

## Lager & Gruppen

1. **Was gehört zusammen?**  
   Eine Regel gilt für eine Gruppe und einen Artikel. Drei Computerlager im Zentrallager teilen sich ein Ziel. Sollen Nord und Süd getrennt bestellen, brauchen sie eigene Gruppen.
2. **Einzelne Lager finden**  
   Unter „Bestände“ nach dem Artikel suchen und „Aufklappen“ wählen. „Details“ zeigt das einzelne Lager. Ist es leer, wähle dort den Artikel aus der Liste.
3. **Namen und Tippfehler**  
   Beim Erfassen ergänzt PST gleiche Namen um eine Nummer. Ändere den Namen unter „Details“ → „Umbenennen“. Die Lager-ID und die Gruppe bleiben erhalten.
4. **Falsche Gruppe korrigieren**  
   Öffne das Gebäude mit Strg + Rechtsklick. Wähle bei einer Plattform die richtige Seite, dann die Gruppe und „Gruppe wechseln“. Die bisherige Regel bleibt in der alten Gruppe. Warte laufende Lieferungen ab.
5. **Terminal auf HUB-Stufe 4**  
   Schalte Pioneer Storage Control im HUB frei. Baue das Pioneer-Lagerterminal unter „Spezial“ und öffne es mit E. `/pst` und Strg + Rechtsklick funktionieren schon vor der Freischaltung.

![105 erfasste Standorte. Drei Lager im Zentrallager enthalten zusammen 60’000 Beton.](images/1.0.0/stock.png)

*105 erfasste Standorte. Drei Lager im Zentrallager enthalten zusammen 60’000 Beton.*

<a href="images/1.0.0/second-container.png"><img width="355" src="images/1.0.0/second-container.png" alt="Beton 2 übernimmt die vorhandene Betonregel der Gruppe Zentrallager."></a>

*Beton 2 übernimmt die vorhandene Betonregel der Gruppe Zentrallager.*

<a name="pst-rules"></a>

## Nachbestellen

1. **Wann startet der Auftrag?**  
   Im einfachen Modus bestellt das Lager unter 50 % nach. Bei einem Ziel von 1000 startet der Auftrag bei 499 oder weniger. Er läuft auch über 500 weiter, bis das Ziel erreicht ist.
2. **Offen und unterwegs**  
   Bei 499 Stück und 200 bereits gebuchten Computern sind noch 301 offen, sofern Platz dafür da ist. „Unterwegs“ umfasst auch reservierte Ware, die noch auf das Beladen wartet.
3. **Eine eigene Schwelle setzen**  
   Öffne „Erweitert“. Bei Minimum 200 und Ziel 1000 startet der nächste Auftrag erst unter 200. Minimum 0 verhindert neue Bestellungen. Das Maximum löst eine Warnung aus. Priorität 9 hat Vorrang.
4. **Wer liefert und wer empfängt?**  
   „Produktion“ gibt Ware oberhalb der Reserve ab. „Bedarf“ und „Reservelager“ empfangen. „Zentrallager“ und „Puffer“ geben auch Überschüsse über Ziel und Reserve ab. „Überlauf“ ruft keinen Zug.
5. **Gespeicherte Regel wiederfinden**  
   Nach dem Speichern filtert PST auf die bestätigte ID. „Alle Regeln anzeigen“ hebt den Filter auf. „Lagerregel“ öffnet dieselbe Regel. Bei einer eigenen Schwelle kannst du mit „Einfach“ auf 50 % umstellen.

**Beispiel mit Beton** · 6’000 Stück als Ziel ergeben 3’000 als Schwelle. Bei genau 3’000 entsteht noch kein neuer Auftrag. Die Bilder zeigen die einfache und die erweiterte Eingabe für dieselbe Gruppe.

<p align="center"><a href="images/1.0.0/stock-simple.png"><img src="images/1.0.0/stock-simple.png" width="46%" alt="Ein Ziel von 6’000 Beton löst unter 3’000 eine Nachbestellung aus."></a> &nbsp; <a href="images/1.0.0/stock-advanced.png"><img src="images/1.0.0/stock-advanced.png" width="46%" alt="Für Beton gelten 3’000 als Minimum, 6’000 als Ziel und 12’000 als Warngrenze."></a></p>

![Gruppen und Regeln zeigt Bestand, Ziel und Warnungen für Beton, Computer und Eisenprodukte.](images/1.0.0/groups.png)

*Gruppen und Regeln zeigt Bestand, Ziel und Warnungen für Beton, Computer und Eisenprodukte.*

<a name="pst-capacity"></a>

## Containerkapazität und leere Container

Öffne **/pst → Gruppen & Regeln → Bearbeiten**. Mit **Feste Menge** bleibt dein Ziel gleich, auch wenn du weitere Container baust. **Containerkapazität** berechnet das Ziel aus den passenden Containern derselben Gruppe. Bestehende Regeln behalten ihre feste Menge, bis du den Modus wechselst und speicherst.

Wenn **Beton** 612 Stück enthält und **Beton 2** und **Beton 3** leer sind, zählt PST alle drei Container derselben Gruppe. Bei 24 + 48 + 48 Plätzen mit je 500 Stück siehst du unter **Gruppen & Regeln** ein Ziel von **60’000** und eine Nachbestellschwelle von **30’000**. Die beiden leeren Container bleiben bei 0 Stück. Deine Namen dürfen von der Sprache des Spiels abweichen. Bereits registrierte Container musst du nicht erneut erfassen.

PST prüft zuerst den Inhalt und merkt sich den letzten eindeutigen Artikel. Bei noch unbekannten leeren Containern vergleicht es die Namen innerhalb der Gruppe ohne eine abschliessende Nummer nach einem Leerzeichen. Wenn die passenden Container unterschiedliche Artikel enthalten, bleibt die Zuordnung offen. Ändert sich der Name oder die Gruppe, prüft PST die automatische Zuordnung erneut.

Für eine gespeicherte Regel öffne **Bearbeiten → Containerkapazität → Leere Container zuordnen**. Markiere die passenden freien Container anhand von ID, Name, Plätzen und Position. Wähle **Zurück zur Regel**, prüfe die Vorschau und klicke auf **Änderungen speichern**. Bei einer früheren Zuordnung kannst du den Artikel am leeren Container über **Bestände → Details** wechseln. Die Plattform und Container anderer Gruppen zählen nicht mit.

| Beton im Lager | Bereits gebucht | Neuer Auftrag bei leerer Entladeseite |
| ---: | ---: | --- |
| 30’000 | 0 | Genau 50 %. Es startet kein neuer Auftrag. |
| 29’999 | 0 | 30’001 Stück bis zum Ziel |
| 24’429 | 1’075 | 34’496 weitere Stück bis zum Ziel |

**Während der Fahrt** kannst du Ziel, Modus, Reserve und Priorität ändern. Eine bestehende Buchung bleibt erhalten, auch wenn die Lieferung das neue Ziel überschreitet. Warte mit dem Löschen der Regel oder mit einem unvereinbaren Rollenwechsel bis nach der Lieferung.

Bestände auf den zugeordneten PTC-Entladeseiten decken Bedarf. Die Plattformplätze, das Dimensionale Depot und Ware auf den Bändern erhöhen die Containerkapazität nicht. Gemischte Container zählen im Kapazitätsmodus nicht mit.

<a name="pst-train"></a>

## Erste Zugfahrt

1. **Am Werk beladen**  
   Lege Computer auf die Beladeseite der ersten PTC-Frachtplattform hinter dem Bahnhof. Strg + Rechtsklick → Beladen. Wähle die Gruppe „Werk“ und die Rolle „Produktion“. Prüfe den Artikel und wähle „Beladen speichern“.
2. **Im Zentrallager entladen**  
   Verbinde die erste PTC-Entladeseite per Band mit den Containern. Strg + Rechtsklick → Entladen. Wähle die bestehende Computerregel für „Zentrallager“ und „Entladen speichern“. Werk und Ziel brauchen verschiedene Gruppen.
3. **Einen Poolzug anmelden**  
   Stelle eine Lok mit einem leeren Güterwagen im selben Netz ab. Vergib einen eindeutigen Namen. Lass den Fahrplan leer, schalte die Automatik aus, docke ab und steige aus. Wähle `/pst` → Züge → Zum Zugpool → Bestätigen.
4. **Die erste Fahrt prüfen**  
   Senke den Gruppenbestand bei Ziel 1000 unter 500. Unter „Aufträge“ siehst du den Bedarf. Unter „Züge“ muss beim Wagen das richtige Ziel mit „Plattform 1“ erscheinen. Prüfe dort „Geladen“ und „Geliefert“.
5. **Wenn du eine feste Strecke willst**  
   Verwende genau zwei Halte, zuerst am Werk, dann am Ziel. Entferne Haltefilter und PTC-Regeln vor der Anmeldung. Wähle bei diesem Zug „Freigeben“. Für wechselnde Lagerbahnhöfe eignet sich der Zugpool.

<p align="center"><a href="images/1.0.0/freight-load.png"><img src="images/1.0.0/freight-load.png" width="46%" alt="Die Beladeseite der PTC-Plattform stellt Alclad-Aluminiumplatten für den Zug bereit."></a> &nbsp; <a href="images/1.0.0/freight-advanced.png"><img src="images/1.0.0/freight-advanced.png" width="46%" alt="Im Werk legt die Produktionsregel unter anderem Reserve und Priorität fest."></a></p>

![Ein Zug ohne Fahrplan kann mit „Zum Zugpool“ angemeldet werden.](images/1.0.0/join-pool.png)

*Ein Zug ohne Fahrplan kann mit „Zum Zugpool“ angemeldet werden.*

<a name="pst-mixed"></a>

## Mischladung einrichten

1. Speichere in **Zentrallager** je eine Regel für Eisenplatten, Eisenstangen und Schrauben. Lege mit **Auffüllen bis** die Ziele fest. Unter der Hälfte öffnet PST einen Auftrag, der bis zum Ziel aktiv bleibt.
2. Setze auf jedes der drei Produktionsbänder einen normalen Smart Splitter. Öffne ihn mit **Strg + Rechtsklick**, wähle **1 Lager**, **Zentrallager** und den jeweiligen Artikel. Aktiviere **Nur bei Auftrag**. Leite **Ausgang A** zum gemeinsamen Förderbandfusionator (Merger). Wähle **Band stoppen** oder einen angeschlossenen **Überlauf**. Für einen eindeutigen Weg zum Merger stelle freie Zusatzfilter auf **Zu**.
3. Verbinde den Merger mit dem Eingang der PTC-Frachtplattform. Wähle dort **Strg + Rechtsklick → Beladen → Mehrere Regeln wählen → Aus Lagerregeln**. Markiere die drei Artikel des Zentrallagers und wähle **Beladen speichern**. PST erstellt dafür fehlende Produktionsregeln mit Reserve 0. Bei einer neuen Plattform heisst die Quellgruppe standardmässig **Produktion**. Bereits erfasste Seiten behalten ihre Stammgruppe. Eigene Quellen wählst du unter **Vorhandene Quellen**.
4. Öffne am Ziel die PTC-Frachtplattform an derselben Wagenposition. Wähle **Entladen → Mehrere Regeln wählen**, markiere die drei Lagerregeln und bestätige mit **Entladen speichern**. Sortiere das gemischte Ausgangsband über einen separat mit **E** eingestellten Smart Splitter. Leite links Eisenplatten, in der Mitte Eisenstangen und rechts Schrauben zu ihren Containern. Wenn ein Ausgang volllaufen kann, plane einen zusätzlichen Überlauf ein.
5. Melde einen leeren Zug unter **/pst → Züge** im Zugpool an. Ein Zug aus dem Pool kann direkt starten. Eine gemeinsame Fahrt setzt dasselbe Bahnhofspaar und dieselbe Wagenposition voraus. Unter **Züge** siehst du eine Zeile pro Artikel, bei allen drei beispielsweise **W1**.

**Was passt in den Wagen?** Von 200 bestellten Eisenplatten, 90 Eisenstangen und 50 Schrauben liegen 180 Platten und 30 Stangen bereit. Der Zug kann diese zusammen mitnehmen. Für eine spätere Fahrt bleiben 20 Platten, 60 Stangen und 50 Schrauben offen.

![PTC zeigt drei Ladeziele für Wagen 01 und als zweiten Halt Lager 4.](images/1.1.7/mixed-freight.webp)

*Eine andere Fahrt nach Lager 4. Die Ladeziele im noch leeren Wagen sind 4’200 Kupferbleche, 1’601 Stahlrohre und 117 Stahlbetonträger. PST erstellt die Itemziele für beide Halte. Du musst sie in PTC nicht von Hand eintragen.*

**Bis zu 16 Artikelarten** teilen sich die Stapelplätze eines Güterwagens. Je Plattformseite kannst du pro Artikel eine Gruppe wählen. Auf der Anfahrt prüft PST bei einem leeren Poolzug noch einmal, welche passenden Artikel hinzugekommen sind. Beim Andocken steht die Auswahl für diesen Halt fest. Tankwagen bleiben sortenrein.

**Bestehende Spielstände** · Ohne Mehrfachauswahl bleiben Gruppenbetrieb und bisherige Splittereinstellungen erhalten. Bei einer bereits registrierten Seite sind beim Einstieg die passenden Gruppenregeln vorausgewählt. Nutze **Auswahl leeren** und markiere gezielt deine Artikel. Eine leer gespeicherte Auswahl pausiert die Seite. Über **Zur Gruppenautomatik** kannst du die Vorauswahl der Stammgruppe wieder erlauben. Änderungen an bereits gebuchten Plattformen müssen bis zur Lieferung warten. Vor dem Test den Spielstand sichern.

<a name="pst-departure"></a>

## Wenn ein Zug mit Teilladung wartet

Lass den Poolzug angemeldet und die Automatik eingeschaltet. Unter **/pst → Züge** zeigt „Prüfung in … s“, wann PST die Freigabe am Ladehalt prüft. Die 30 Sekunden Spielzeit beginnen, sobald PST die Teilladung erkennt. Jedes weitere geladene Stück und das erneute Laden des Spielstands starten die Frist neu. Ein komplett leerer Zug erhält keine Freigabe für eine Teilladung.

- **Transfer läuft** bedeutet, dass ein Wagen noch beladen oder entladen wird oder der Transfer noch aussteht. PST prüft erneut, sobald die Plattform wartet.
- **PTC-Halt prüfen** erscheint, wenn die Bestätigung für den Ladehalt fehlt. PST versucht automatisch, den tatsächlichen Halt wieder mit dem gespeicherten Auftrag zu verbinden.
- **Freigabe erneut prüfen** bedeutet, dass PTC die Abfahrt noch nicht bestätigt hat. PST versucht es nach fünf Sekunden erneut. Die Buchungen bleiben erhalten.
- **Abfahrt angefordert** bedeutet, dass PTC die Abfahrt eingeleitet hat. Am Ziel zählt die tatsächlich entladene Menge.

**Beispiel** · Der Wagen enthält 38 Stahlbetonträger. Von den ebenfalls bestellten 115 Stahlträgern liegt keiner bereit. Stahlrohre sind ein anderer Artikel. Sobald PST die Abfahrt freigeben kann, liefert der Zug die 38 Stahlbetonträger. Die fehlenden Stahlträger bleiben offen.

**Fehlende Artikel prüfen** · Unter **Züge** siehst du die Menge auf der Beladeseite je gebuchtem Artikel und bis zu vier weitere Produkte mit dem Grund, warum sie fehlen. Prüfe offene Aufträge, die Reserve am Werk, die Regeln an beiden Halten und den Platz am Ziel. Nach dem Andocken neu eingetroffene Artikel kommen bei der nächsten Planung infrage.

Wenn nach dem Laden des Spielstands die Bestätigung des Halts fehlt, prüft PST Zug, Ladung, Fahrplan und beide PTC-Regeln. Lass die Automatik eingeschaltet und den Fahrersitz frei. Eine manuelle Freigabe gehört nicht zum normalen Ablauf.

<a name="pst-standby"></a>

## Wartebahnhof

1. **Einen freien Platz bauen**  
   Baue im selben Schienennetz einen normalen Bahnhof oder PTC-Bahnhof auf einem eigenen Gleis. Plane Platz für den ganzen Zug ein. Leerplattformen sind erlaubt. Entferne Ladeplattformen und reguläre Fahrplanhalte.
2. **Bahnhof markieren**  
   Ziele auf das Bahnhofsgebäude. Drücke Strg + Rechtsklick → „Als Wartebahnhof markieren“. Alternativ nutze `/pst` → + Erfassen → Markieren → Bestätigen.
3. **Nach dem Entladen**  
   Ein Poolzug übernimmt zuerst einen passenden Folgeauftrag. Sonst fährt er zu einem freien Wartebahnhof. Pro Bahnhof wartet ein Zug. Ohne freien Platz kann der Zug am Ziel bleiben.
4. **Der Zug fährt immer weiter**  
   Prüfe unter „Züge“ die Zielgruppe des Wagens und unter „Gruppen & Regeln“ die zugehörige ID. Eine leere Plattform in einer zweiten Gruppe kann weiter bestellen, obwohl deine Container voll sind.

<a href="images/1.0.0/standby.png"><img width="355" src="images/1.0.0/standby.png" alt="Die Wartestation ist bereits markiert. Der Knopf entfernt nur die Markierung."></a>

*Die Wartestation ist bereits markiert. Der Knopf entfernt nur die Markierung.*

![Der Poolzug Testzug wartet an der Wartestation auf den nächsten Auftrag.](images/1.0.0/trains.png)

*Der Poolzug Testzug wartet an der Wartestation auf den nächsten Auftrag.*

<a name="pst-stations"></a>

## Drei Lagerbahnhöfe

### Ein gemeinsames Lager mit mehreren Entladestationen

Erfasse an jedem Ziel die **Entladeseite** mit denselben Lagerregeln und den passenden Wagenpositionen. Ein Zug aus dem Pool fährt pro Auftrag zu genau einem dieser Ziele. Bei gleicher Priorität vergleicht PST die mögliche Gesamtladung in Stapeln. Bei Gleichstand bevorzugt es mehr Artikelpositionen und danach mehr freie Plätze. Feste Linien behalten ihren Fahrplan. Ware auf allen zugeordneten Entladeseiten zählt bei der Berechnung des gemeinsamen Bedarfs mit.

**Ziel gewechselt** erscheint unter **/pst → Züge**, wenn der Zug zu einer anderen Entladestation fährt. PST prüft unterwegs etwa alle fünf Sekunden, ob eine andere freie Plattform im selben Schienennetz mehr leere Plätze hat. Die gesamte gebuchte Ladung muss dort unter denselben Lagerregeln an denselben Wagenpositionen Platz haben. Verbinde alle Alternativen so, dass der Zug sie aus seiner Fahrtrichtung erreichen kann.

Ein Poolzug mit Stückgut darf das Ziel auf dem Weg zum Werk und nach dem Beladen je einmal wechseln. Passt die Ladung später nicht mehr hinein, kann er erneut ausweichen. Während des Andockens, bei manueller Steuerung, bei einem festen Fahrplan oder bei Tankladungen bleibt das Ziel unverändert.

### Getrennte Gruppen mit eigener Priorität

1. **Die Position bestimmt den Wagen**  
   Zähle ab der Lok. Auf Platz 1 steht eine Leerplattform, auf Platz 2 die PTC-Frachtplattform für Beton. Verwende am Werk und an jedem Ziel die gleiche Anordnung. Der Zug braucht zwei Wagen.
2. **Jedes Ziel erhält eine Gruppe**  
   Erfasse die Beladeseite als „Betonwerk“. Ordne jede Entladeseite samt ihren Containern genau einer Zielgruppe zu, etwa Nord, Süd oder West. Für jede Zielgruppe gilt „Auffüllen bis 3000“.
3. **Welches Ziel gewinnt?**  
   Nord hat 400 Stück und Priorität 9, Süd 200 und Priorität 5. West hat 1600 und noch keinen Auftrag. Sind beide Fahrten möglich, fährt Wagen 2 zuerst nach Nord. Eine Fahrt bedient ein Bahnhofspaar.
4. **Ein gemeinsames Ziel**  
   In einer gemeinsamen Gruppe zählen 400 + 200 + 1600 als 2200. Ohne laufenden Auftrag startet bei Ziel 3000 keine Fahrt, weil 2200 über 1500 liegt. Die Gruppenzuordnung bestimmt den Bedarf. PST verfolgt keine Förderbänder.

<a name="pst-splitter"></a>

## Smart Splitter

1. **Ein Lager verbinden**  
   Ziele auf den Smart Splitter und drücke Strg + Rechtsklick. Wähle dein Ziellager, zum Beispiel „Zentrallager“. Bei mehreren Artikeln klicke auf das gewünschte Bild. Prüfe Ausgang A in Bandrichtung und wähle „Steuerung aktivieren“.
2. **Artikel oder Lager fehlt**  
   PST zeigt gespeicherte Lagerregeln für Stückgut. Fehlt ein Artikel, speichere unter „Bestände → Lagerregel“ die Menge bei „Auffüllen bis“. Öffne den Splitter erneut. Du kannst nach Gruppe oder Artikel suchen. Bei nur einer Regel ist A vorausgewählt.
3. **Warum steht bei E dreimal „Nichts“?**  
   „Band stoppen“ schliesst alle Ausgänge, wenn das Ziel gedeckt ist oder Platz fehlt. E zeigt die aktuellen Filter. Strg + Rechtsklick zeigt die Zuordnung. Für ein anderes Ziel wähle „Steuerung trennen“ und öffne den Splitter erneut.
4. **Weiterleiten, wenn das Lager voll ist**  
   Beispiel für Rahmen am rechten Band. Wähle A → Rechts, oben „Überlauf“ und bei „Am Ziel“ → Mitte. Schliesse das mittlere Band an. Klicke „Filter speichern“. Bei einem neuen Splitter wähle „Steuerung aktivieren“.
5. **Stau vor dem Ziel**  
   Die unteren Filter gelten während der Belieferung. „Überlauf“ hilft bei Stau. „Andere“ nimmt Artikel ohne eigenen Filter, „Beliebig“ alle und „Zu“ keinen. Im Modus **Bis zum Ziel** prüft der Splitter Ziel, Platz und gebuchte Ware unabhängig von der 50-%-Schwelle. **Nur bei Auftrag** öffnet den Ausgang zum Merger nur bei offenem Bedarf. Ware auf dem Band kann noch nachlaufen.
6. **Zuerst A, dann B, dann Überlauf**  
   Bei „2 Lager“ zeigt B nur andere Gruppen für denselben Artikel. Ein eindeutiges B ist vorausgewählt. Klicke auf eine Karte, um die Auswahl zu ändern. Prüfe die Bänder und lass beide Zusatzfilter auf „Zu“. Der dritte Ausgang dient als Überlauf.

**Beispiel** · Wenn du «Zentrallager» öffnest, erscheinen alle Artikel mit gespeicherter Stückgutregel. Klicke auf das Bild und prüfe das Ziel. Bei zwei Zielen zählen A und B ihren Bestand getrennt.

<p align="center"><a href="images/1.0.0/splitter-items.png"><img src="images/1.0.0/splitter-items.png" width="46%" alt="Der Smart Splitter zeigt die verfügbaren Artikel einer Gruppe mit Bild und Zielmenge."></a> &nbsp; <a href="images/1.0.0/splitter-outputs.png"><img src="images/1.0.0/splitter-outputs.png" width="46%" alt="Modulare Rahmen laufen zur Mitte. Bei 1’200 Stück schliesst „Band stoppen“ alle Ausgänge."></a></p>

![Unter Verteilung zeigt der Splitter im Computerwerk, dass das Band gestoppt ist.](images/1.0.0/distribution.png)

*Unter Verteilung zeigt der Splitter im Computerwerk, dass das Band gestoppt ist.*

<a name="pst-fluids"></a>

## Tanks & Ventile

1. **Einen Tank erfassen**  
   Erfasse den Tank mit Strg + Rechtsklick. Wähle eine Gruppe für dieses Medium. Mengen gibst du in m³ mit bis zu drei Nachkommastellen ein. Ein Tank enthält jeweils eine Flüssigkeit oder ein Gas.
2. **Zulauf steuern**  
   Öffne das Zulaufventil oder die regelbare Pumpe. Visiere das Gerät an und wähle `/pst` → + Erfassen. Gib die ID der Flüssigkeitsregel ein und aktiviere die Steuerung. Das Minimum muss grösser als 0 sein.
3. **Wann öffnet das Ventil?**  
   Bei Ziel 100 m³ und Minimum 50 m³ öffnet das Ventil unter 50 m³ und schliesst am Ziel. Gebuchte Lieferungen zählen mit. Prüfe bei ausbleibendem Durchfluss auch die Rohrverbindung.
4. **Ein Tankwagen bleibt leer**  
   Verwende an beiden Bahnhöfen PTC-Flüssigkeitsplattformen auf derselben Position. Bedarf, verfügbarer Vorrat, Bestand an der Beladeseite und Platz am Ziel müssen für einen vollen Wagen reichen.

<a name="pst-depot"></a>

## Depot & Bestände

1. **Wo sind die Computer?**  
   Öffne `/pst` → Depot und suche „Computer“. Dort siehst du den weltweiten Bestand, das Limit und den freien Platz. Den Uploader brauchst du dafür nicht zu erfassen.
2. **Violette Zeile richtig lesen**  
   In „Bestände“, „Gruppen & Regeln“ und „Aufträge“ steht der gleiche Depotbestand beim jeweiligen Artikel. Zähle ihn nur einmal. PST rechnet ihn keiner Lagergruppe an.
3. **Warum bestellt das Lager weiter?**  
   Ein Uploader kann neue Ware sofort aus dem Lager ins Depot weiterleiten. Vergleiche beide Anzeigen. Entscheidend für den laufenden Auftrag ist der Bestand der erfassten Gruppe.
4. **Füllstand und Trend**  
   „Δ“ zeigt die Nettoänderung pro Minute. Warte mindestens zehn Sekunden auf den ersten Messwert. Bei gemischten Containern hängen mögliche Stückzahlen auch von freien Plätzen und angefangenen Stapeln ab.

![Das Dimensionale Depot zeigt Menge, Limit und freien Platz pro Artikel.](images/1.0.0/depot.png)

*Das Dimensionale Depot zeigt Menge, Limit und freien Platz pro Artikel.*

<a name="pst-issues"></a>

## Fehlersuche

1. **Kein Ziel**  
   Schliesse das Menü und stecke das Bauwerkzeug weg. Ziele aus höchstens 30 m auf das Gehäuse. Öffnet E das richtige Gebäude? Schliesse es wieder und drücke Strg + Rechtsklick ohne Umschalt- oder Alt-Taste.
2. **Regel fehlt oder zeigt 0**  
   Lösche die Suche und zeige alle Regeln an. Prüfe Gruppe, Artikel und Regel-ID. „Neue Regel“ ist ein Entwurf. Öffne bestehende Regeln über „Bearbeiten“. Nach einer fremden Änderung öffnest du die Auswahl erneut.
3. **Kein Zugangebot**  
   Prüfe die zweite Gruppe am Werk. Hat sie eine Produktionsregel für denselben Artikel und mehr Vorrat als die Reserve? Liegt die Ware bereits auf der Beladeseite? Ein Splitter allein ist keine Zugquelle.
4. **Keine passende Route**  
   Prüfe die Wagenposition an beiden Bahnhöfen, den Plattformtyp und den freien Platz am Ziel. Kontrolliere dann das Schienennetz. Bei „Strecke prüfen“ prüfe Fahrtrichtung, Signale und Strom.
5. **Band gestoppt oder manuell geändert**  
   Bei Stopp prüfe im Kapitel „Smart Splitter“ den oberen Überlauf. Nach einer manuellen Filteränderung prüfe die Filter mit E und verbinde den Splitter bei Bedarf erneut. Beim Trennen bleiben manuell geänderte Filter erhalten.

![Für 1’200 modulare Rahmen fehlt ein Angebot per Zug. Die Bandverteilung arbeitet unabhängig davon.](images/1.0.0/orders.png)

*Für 1’200 modulare Rahmen fehlt ein Angebot per Zug. Die Bandverteilung arbeitet unabhängig davon.*

<a name="pst-server"></a>

## Server & Rechte

1. **Ohne Einrichtung starten**  
   Seit PST 0.12.10 können auf einem dedizierten Server alle Spieler ohne Eintrag in der Game.ini Lager, Splitter und Züge bearbeiten. Steige ins Spiel ein und öffne `/pst`. Oben sollte „Bearbeitung aktiv“ stehen.
2. **Nur Lesezugriff**  
   Öffne `/pst` nach dem Einstieg erneut. Prüfe, ob auf dem Server und allen PCs dieselbe PST-Version und Pioneer Train Control 1.6.4 laufen. Ein lokal gehostetes Spiel erlaubt standardmässig nur dem Host Änderungen.
3. **Vorhandene Servereinstellung**  
   Ein vorhandenes AllowRemoteChanges=True unter [PioneerStorageControl] in der Game.ini darf bleiben. AllowRemoteChanges=False sperrt Gäste auch auf einem dedizierten Server. Die Mod ändert diese Einstellung nicht.
4. **Änderungen gemeinsam prüfen**  
   Speichere eine Regel. Lass einen zweiten Spieler dieselbe ID unter „Gruppen & Regeln“ öffnen. Nach dem nächsten Speichern und Laden der Welt sollten Gruppe, Zielmenge und ID weiterhin übereinstimmen.
