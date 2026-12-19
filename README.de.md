<p align="center"><img src="docs/images/1.0.0/logo.png" width="208" alt="Pioneer Storage Control"></p>

# Pioneer Storage Control 1.1.7 · Beta

[English](README.md) · [Anleitung mit Bildern](docs/GUIDE.de.md) · [Änderungen](CHANGELOG.md) · [Pioneer Train Control](https://github.com/DerDoesewicht/PioneerTrainControl)

**Ein Lagerziel für drei Container, ein Güterwagen für mehrere Produkte.** Öffne `/pst`, um die Bestände deiner Fabrik zu sehen. Lege für jede Gruppe und jeden Artikel fest, wann Nachschub nötig ist. PST steuert Smart Splitter und schickt freie Züge zu passenden PTC-Plattformen.

[Containerkapazität berechnen](docs/GUIDE.de.md#pst-capacity) · [Mischladung einrichten](docs/GUIDE.de.md#pst-mixed) · [Warum wartet mein Zug?](docs/GUIDE.de.md#pst-departure)

## Drei Produkte in einem Wagen

Im Beispiel fährt der Zug nach **Lager 4**. PST hat für denselben Wagen **4’200 Kupferbleche, 1’601 Stahlrohre und 117 Stahlbetonträger** eingeplant. Das Bild zeigt die Ladeziele in Pioneer Train Control. Der Wagen ist hier noch leer.

![PTC zeigt drei Ladeziele für Wagen 01 und als zweiten Halt Lager 4.](docs/images/1.1.7/mixed-freight.webp)

1. Speichere am Ziel für jeden Artikel eine Lagerregel. Verbinde an der Produktion je einen Smart Splitter über **Nur bei Auftrag** mit der passenden Regel. Führe die Bänder an einem Merger zusammen.
2. Wähle am Werk **Strg + Rechtsklick → Beladen → Mehrere Regeln wählen → Aus Lagerregeln**. Markiere die Artikel und speichere. Am Ziel wählst du **Entladen → Mehrere Regeln wählen** an derselben Wagenposition. Speichere dieselben Artikel und sortiere sie hinter der Plattform.
3. Gib einem leeren Zug mit einer Lok vorne einen eindeutigen Namen. Lass den Fahrplan leer, schalte die Automatik für die Anmeldung aus, docke ab und steige aus. Wähle **/pst → Züge → Zum Zugpool**. PST legt die beiden Halte und die Ladeziele pro Fahrt an.

Ein Güterwagen kann bis zu **16 Artikelarten** aufnehmen. Auf der Anfahrt prüft PST Angebot, Bedarf und freie Plätze. Ein Poolzug kann zu einer Entladestation mit mehr Platz wechseln, wenn sie die gesamte Buchung annehmen kann.

**Neu in 1.1.7** · Hat ein Poolzug bereits Stückgut geladen und kommt 30 Sekunden Spielzeit lang nichts dazu, prüft PST die Abfahrt. Laufende Transfers müssen zuerst enden. Unter **Züge** siehst du den Countdown und den Stand der Freigabe. Nach dem Laden eines Spielstands prüft PST auch, ob PTC den Halt noch erkennt.

![Ein Zug ohne Fahrplan kann mit „Zum Zugpool“ angemeldet werden.](docs/images/1.0.0/join-pool.png)

Markiere bei Bedarf einen freien Bahnhof ohne Frachtplattform als Wartebahnhof. Nach der Lieferung übernimmt der Zug den nächsten passenden Auftrag oder fährt zu einem freien Wartebahnhof im selben Netz.

## Wann bestellt das Lager nach?

Lege Beton in einen Container, stecke das Bauwerkzeug weg und drücke **Strg + Rechtsklick**. Erfasse den Container in deiner Lagergruppe. Öffne **/pst → Bestände → Lagerregel** und wähle das Ziel.

| Einstellung | Beispiel | Neue Bestellung bei |
| --- | --- | ---: |
| Feste Menge | Auffüllen bis 6’000 Stück | unter 3’000 |
| Containerkapazität | 24 + 48 + 48 Plätze mit je 500 Beton ergeben 60’000 Stück | unter 30’000 |

Bei genau 50 % beginnt keine neue Bestellung. Ein offener Auftrag läuft bis zum Ziel weiter. Bereits gebuchte Lieferungen zählen mit. Du kannst das Ziel während der Fahrt ändern. Bestehende Buchungen bleiben erhalten.

![105 erfasste Standorte. Drei Lager im Zentrallager enthalten zusammen 60’000 Beton.](docs/images/1.0.0/stock.png)

## Wohin soll das Band liefern?

Mit **Strg + Rechtsklick** auf einen Smart Splitter wählst du Lagergruppe und Artikelbild. **Bis zum Ziel** versorgt das Lager, solange Platz ist und Ware fehlt. **Nur bei Auftrag** öffnet den Ausgang zum Merger, solange ein Auftrag ungedeckten Bedarf hat.

<p align="center"><a href="docs/images/1.0.0/splitter-items.png"><img src="docs/images/1.0.0/splitter-items.png" width="46%" alt="Der Smart Splitter zeigt die verfügbaren Artikel einer Gruppe mit Bild und Zielmenge."></a> &nbsp; <a href="docs/images/1.0.0/splitter-outputs.png"><img src="docs/images/1.0.0/splitter-outputs.png" width="46%" alt="Modulare Rahmen laufen zur Mitte. Bei 1’200 Stück schliesst „Band stoppen“ alle Ausgänge."></a></p>

Für zwei Lager wählst du eine zweite Gruppe für denselben Artikel. Setze für strikte Priorität beide freien Filter auf **Zu**. Dann versorgt das Band zuerst A und danach B. Wenn beide Ziele gedeckt sind, kann PST das Band stoppen oder überschüssige Ware auf ein angeschlossenes Überlaufband leiten.

## Terminal, Tanks und Depot

Schalte das Terminal auf **HUB-Stufe 4** frei, baue es unter **Spezial** und öffne es mit **E**. Der Chatbefehl `/pst` und die Tastenkombination funktionieren schon vorher. Für Tanks regelt ein verknüpftes Einlassventil den Zufluss in m³. Das **Dimensionale Depot** hat eine eigene Anzeige. Sein Inhalt zählt separat vom Lagerbestand der Gruppe.

## Voraussetzungen

**Satisfactory ab CL 520140** · **SML `^3.12.1`** · **[Pioneer Train Control 1.6.4](https://github.com/DerDoesewicht/PioneerTrainControl)**

Sichere den Spielstand und installiere **PST 1.1.7** auf dem Server und allen Clients. Auf dedizierten Servern können alle Spieler ohne Eintrag in der `Game.ini` Änderungen speichern. Ein ausdrücklich gesetztes `AllowRemoteChanges=False` sperrt Gäste. In lokal gehosteten Spielen darf standardmässig nur der Host bearbeiten.

[Anleitung mit Bildern](docs/GUIDE.de.md) · [English guide](docs/GUIDE.md) · [Änderungen seit 1.0.0](CHANGELOG.md)
