# Überblick

Das Web Tracking Thema kann in mindestens zwei Workstreams geteilt werden, die (zumindest anfangs) weitestgehend getrennt voneinander laufen:

1. Unterrichtsmaterialen
2. Website

wobei die Analyse der Unterrichtsmaterialien dringender ist uns somit höher priorisiert wird.

# Unterrichtsmaterialien

## Hintergrund

SonS möchte wissen, welche Unterrichtsmaterialien (gruppiert in verschiedene Kategorien/Themenbereiche) wie genutzt werden. Weil die entsprechenden Materialien derzeit entweder im Print oder als PDF zur Verfügung stehen, werden dafür die Print Bestellungen und Downloadzahlen herangezogen. Letztere werden Quartalsweise im folgenden Prozess aufbereitet:

## Prozess

1. Liste aller Downloads via Matomo erstellen
2. Diese Liste um Downloads von nicht-Unterrichtsmaterialien bereinigen
3. Runtergeladene Unterrichtsmaterialien kategorisieren
    * Wenn Materialien vorher schon runtergeladen wurden, dann besteht i.d.R. schon eine Kategorie, der sie zugeordnet werden können
    * Wenn Materialien vorher nicht runtergeladen wurden, dann müssen diese noch einer (ggf. neuen) Kategorie zugeordnet werden
4. Tabelle mit Downloads je Monat je Kategorie je Website erstellen

## Problem

Im Moment wird für den oben beschriebenen Prozess _MS Access_ verwendet. Dort muss man die jeweiligen Schritte für jede Anfrage erneut durchlaufen - das frisst Zeit und scheint vermeidbar zu sein.

Ein Großteil der (geläufigen) Unterrichtsmaterialen ist bereits kategorisiert und monatlich werden nicht allzu viele neue Dokumente veröffentlicht. Nichtsdestotrotz tauchen regelmäßig unkategorisierte Materialien auf. Außerdem können die Kategorien nicht anhand von Dateipfaden oder Namen erkannt werden. Deshalb ist der Prozess manuell und wird auch zumindest zum Teil manuell bleiben.

## Zielbild

Ein halbautomatisierter Prozess, der irgendeine Art von User Interface (und sei es *eine* Excel Datei) beinhaltet, sodass bisher unkategorisierte Dokumente Kategorisiert werden und eventuelle Edge Cases bearbeitet werden können. Am Ende dieses Prozesses soll zum einen eine Tabelle (wie oben in Schritt 4 beschrieben) sowie ein Datenformat stehen, das es dem editor (viewer?) ermöglicht, die Downloads nach Kategorie, Datum & Website zu analysieren.


## UserInnen

Daniela wird weiterhin editor sein. Alle anderen werden die Rolle der viewer einnehmen. Heißt: Daniela muss _das Ding_ bedienen können und alle anderen müssen auf den Output zugreifen können.

## Anforderungen

- [ ] User Interface
- [ ] ...

## Bonus

Wegen einem Relaunch der SonS-EU-Website haben sich die Dateipfade der Unterrichtsmaterialien geändert, sodass ein und dieselbe Datei doppelt in der Liste der Downloads auftauchen kann (nämlich mit dem alten und dem neuen Dateipfad). Das ist ärgerlich, weil bisher nur (oder überwiegend?) die alten Pfade mit Kategorien versehen sind. Wir sollten also mal schauen, wie wir (vielleicht mit ```stringr```?) dafür sorgen, dass sowohl alte als auch neue Dateipfade mit Unterrichtsmaterialen und somit auch mit Kategorien gematched werden können.

# Website

lorem ipsum