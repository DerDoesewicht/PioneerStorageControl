<p align="center"><img src="docs/images/1.0.0/logo.png" width="208" alt="Pioneer Storage Control"></p>

# Pioneer Storage Control 1.0.0

[English](README.md) · [Anleitung mit Bildern](docs/GUIDE.de.md) · [Änderungen](CHANGELOG.md) · [Pioneer Train Control](https://github.com/DerDoesewicht/PioneerTrainControl)

**Wie viel Beton liegt im Zentrallager?** In dieser Fabrik sind es 60’000 Stück in drei Lagern. Öffne `/pst`, suche Beton und klappe die Zeile auf. Du siehst, wo noch Platz ist und wie schnell sich der Vorrat verändert.

![105 erfasste Standorte. Drei Lager im Zentrallager enthalten zusammen 60’000 Beton.](docs/images/1.0.0/stock.png)

## Das erste Lager einrichten

1. Lege Beton in einen Container. Stecke das Bauwerkzeug weg und drücke **Strg + Rechtsklick** auf den Container.
2. Gib ihm einen Namen, wähle die Gruppe **Zentrallager** und bestätige mit **Erfassen**. Für weitere Container derselben Gruppe darfst du den Namen wiederverwenden. PST ergänzt eine Nummer.
3. Öffne **Bestände → Lagerregel** und speichere unter **Auffüllen bis** den Wert **6’000**. Das Ziel gilt für alle Betonlager dieser Gruppe zusammen.

| Bestand | Bereits gebucht | Was passiert bei 6’000 als Ziel? |
| ---: | ---: | --- |
| 3’000 | 0 | Kein neuer Auftrag. Der Bestand liegt genau bei 50 %. |
| 2’999 | 0 | PST fordert 3’001 Stück an, sofern Platz frei ist. |
| 2’999 | 1’000 | Weitere 2’001 Stück fehlen. |

Ein laufender Auftrag bleibt bis zum Ziel aktiv. Unter **Erweitert** kannst du eine eigene Schwelle wählen. Das Maximum löst eine Warnung aus.

## Wohin soll das Band liefern?

Drücke **Strg + Rechtsklick** auf einen normalen Smart Splitter. Wähle die Zielgruppe und bei mehreren Treffern das Artikelbild. Du brauchst keine Regel-ID. Ein fehlender Artikel erscheint, sobald du seine Lagerregel gespeichert und den Splitter neu geöffnet hast.

<p align="center"><a href="docs/images/1.0.0/splitter-items.png"><img src="docs/images/1.0.0/splitter-items.png" width="46%" alt="Der Smart Splitter zeigt die verfügbaren Artikel einer Gruppe mit Bild und Zielmenge."></a> &nbsp; <a href="docs/images/1.0.0/splitter-outputs.png"><img src="docs/images/1.0.0/splitter-outputs.png" width="46%" alt="Modulare Rahmen laufen zur Mitte. Bei 1’200 Stück schliesst „Band stoppen“ alle Ausgänge."></a></p>

Links siehst du die Suche. Rechts ist ein Splitter für modulare Rahmen eingerichtet. **Band stoppen** schliesst am Ziel alle Ausgänge. Wähle **Überlauf**, wenn die Ware stattdessen auf einem anderen Band weiterlaufen soll.

Für zwei Lager wählst du eine zweite Gruppe mit demselben Artikel. Setze beide Zusatzfilter auf **Zu**, damit zuerst A, dann B und zuletzt der Überlauf beliefert werden. Prüfe die Richtung der angeschlossenen Bänder und wähle **Steuerung aktivieren**.

## Einen freien Zug losschicken

- **Am Werk** registrierst du die Beladeseite einer PTC-Plattform unter **Produktion**.
- **Am Ziel** registrierst du die Entladeseite auf derselben Wagenposition und wählst die vorhandene Lagerregel. Quelle und Ziel brauchen verschiedene Gruppen.
- **Im Zugpool** meldest du einen eindeutig benannten Zug mit einer Lok vorne, leeren Wagen und leerem Fahrplan an. Schalte die Automatik aus, docke ab und steige aus. Wähle **Züge → Zum Zugpool**.

![Ein Zug ohne Fahrplan kann mit „Zum Zugpool“ angemeldet werden.](docs/images/1.0.0/join-pool.png)

Markiere bei Bedarf einen freien Bahnhof ohne Ladeplattformen als Wartebahnhof. Ein Poolzug ohne Folgeauftrag fährt nach dem Entladen zu einem freien Platz im selben Netz. **Kein Zugangebot** bedeutet, dass gerade keine andere Gruppe diesen Artikel für eine Fahrt anbietet.

## Terminal, Tanks und Depot

Das Lagerterminal schaltest du auf **HUB-Stufe 4** frei. Baue es unter **Spezial** und öffne es mit **E**. Der Chatbefehl `/pst` und der Kurzbefehl zum Erfassen funktionieren schon vorher.

Bei Tanks misst PST in m³. Ein verknüpftes Zulaufventil öffnet unter dem Minimum und schliesst am Ziel. Unter **Depot** siehst du den weltweiten Vorrat separat. Er zählt für die Nachbestellung der Lagergruppe nicht mit.

## Voraussetzungen

**Satisfactory ab CL 520140** · **SML `^3.12.1`** · **[Pioneer Train Control 1.6.4](https://github.com/DerDoesewicht/PioneerTrainControl)**

Verwende auf Server und Clients **Pioneer Storage Control 1.0.0**. Auf dedizierten Servern können alle Spieler ohne Eintrag in der `Game.ini` Änderungen speichern. Ein vorhandenes `AllowRemoteChanges=False` sperrt Gäste. Bei lokal gehosteten Sitzungen darf standardmässig nur der Host bearbeiten.

[Zur bebilderten Anleitung](docs/GUIDE.de.md) · [English guide](docs/GUIDE.md)
