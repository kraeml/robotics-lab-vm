# microSD-Karte für ROS 2 auf dem Raspberry Pi: 32 GB, Class 10, A1

Auf dem Pi liegt das Betriebssystem samt installierter Software und deinen Projektdaten. Die Speicherkarte beeinflusst deshalb sowohl den verfügbaren Platz als auch, wie flott sich das System anfühlt.

Dieser Artikel hilft dir bei der Auswahl der Karte. Er beschreibt **nicht** die Installation von Raspberry Pi OS oder ROS 2. Die Empfehlungen richten sich an Einsteiger, die ROS 2 ausprobieren und kleine Projekte bearbeiten wollen – nicht an umfangreiche Builds oder dauerhafte Datenaufzeichnung.

## Die Kurzfassung

Für den Einstieg ist eine **microSD-Karte mit 32 GB, Class 10 und A1** von einem Markenhersteller ein vernünftiger Kompromiss zwischen Preis und Nutzen. Das ist keine technische Mindestanforderung und kein Versprechen, dass jeder ROS-2-Einsatz damit auskommt. Bei größeren Projekten, vielen Builds oder Rosbags (Aufzeichnungen von ROS-2-Nachrichten) ist eine größere Karte sinnvoll.

## Warum 32 GB ein Kompromiss sind

Ein schlankes Betriebssystem braucht zunächst nicht besonders viel Platz. Hinzu kommen ROS-2-Pakete, Abhängigkeiten und dein eigener Workspace. Auch beim Bauen aus dem Quellcode entstehen zusätzliche Dateien. Für erste Übungen und kleine Projekte sind 32 GB ein bezahlbarer Einstieg mit etwas Reserve.

Die tatsächlich benötigte Größe hängt davon ab, welches Betriebssystem und welche Pakete du installierst und wie groß deine Projekte werden. Auch die aufgedruckte Kapazität steht nicht vollständig für eigene Dateien zur Verfügung: System und Partitionen belegen Platz, und Betriebssysteme zeigen die nutzbare Kapazität oft kleiner an. Prüfe den freien Speicher nach der Einrichtung mit `df -h`.

Wenn du viele Pakete selbst baust, große Datensätze speicherst oder Rosbags aufzeichnest, plane mehr Speicher ein. Für längere Aufzeichnungen ist ein externes Laufwerk oft geeigneter, statt die Systemkarte schnell zu füllen.

> **Merke:** 32 GB sind hier die Empfehlung für einen günstigen Einstieg – nicht die richtige Größe für jedes ROS-2-Projekt.

## SDHC oder SDXC?

SDHC bezeichnet Karten mit **mehr als 2 GB bis einschließlich 32 GB**. SDXC beginnt bei **mehr als 32 GB**. Eine Karte mit genau 32 GB ist also SDHC; typische größere Karten mit 64 GB sind SDXC. Der Raspberry Pi unterstützt beide Kartentypen. Achte bei einer größeren Karte darauf, dass auch dein Kartenleser und die verwendeten Werkzeuge sie unterstützen.

```text
Karte (32 GB)
├── System und Partitionen
├── Installierte Software und ROS-2-Pakete
└── Freier Platz für kleine Projekte und eigene Dateien
```

## Die Kennzeichnungen verstehen

### Class 10 und U1

**Class 10 (C10)** und **U1** sind Geschwindigkeitsklassen für eine Mindestleistung beim sequenziellen Schreiben – also beim Schreiben größerer, zusammenhängender Datenblöcke. Beide stehen für mindestens 10 MB/s unter den jeweiligen Standardbedingungen. Die Kennzeichnungen gehören aber zu verschiedenen Klassen und sind nicht einfach austauschbar. Eine Karte kann beide Logos tragen.

Für den normalen Systembetrieb sagt dieser Wert allein wenig darüber aus, wie schnell viele kleine Dateien geöffnet und geschrieben werden. Genau solche Zugriffe treten bei einem Betriebssystem und beim Bauen von Software häufig auf.

### A1 und A2

Die Application Performance Class beschreibt Mindestwerte für zufällige Zugriffe in kleinen Blöcken und zusätzlich eine sequenzielle Schreibleistung:

| Klasse | Zufälliges Lesen | Zufälliges Schreiben | Sequenzielles Schreiben |
|---|---:|---:|---:|
| A1 | mindestens 1.500 IOPS | mindestens 500 IOPS | mindestens 10 MB/s |
| A2 | mindestens 4.000 IOPS | mindestens 2.000 IOPS | mindestens 10 MB/s |

**IOPS** zählt, wie viele einzelne Ein-/Ausgabezugriffe pro Sekunde verarbeitet werden. Die Werte sind standardisierte Mindestwerte unter festgelegten Messbedingungen, keine Garantie für eine bestimmte gefühlte Geschwindigkeit im Raspberry Pi.

Für einen Einsteiger ist A1 eine sinnvolle Orientierung für System- und Programmzugriffe. A2 kann schneller sein, aber die Karte allein reicht nicht: Die höhere A2-Leistung ist nur mit einer A2-fähigen Karte **und** einem Host nutzbar, der A2 unterstützt. Deshalb ist A2 kein Muss und nicht automatisch den Aufpreis wert.

> **Merke:** C10/U1 beschreiben vor allem sequenzielles Schreiben. A1/A2 geben zusätzlich Anhaltspunkte für viele kleine Zugriffe – für ein Betriebssystem oft die interessantere Kennzahl.

## Grenzen der Kennzeichnungen

- **Mindestwerte, keine Rangliste aller Karten:** Karten mit gleichem Logo können sich im Alltag unterscheiden. Der Kartenleser und der Pi beeinflussen das Ergebnis ebenfalls.
- **Keine Aussage zur Lebensdauer:** Geschwindigkeitsklassen sagen nicht, wie viele Schreibzyklen eine Karte verträgt.
- **Keine Ausfallsicherheit:** Auch Markenmedien können ausfallen. Sichere wichtige Projekte und Konfigurationen zusätzlich.
- **Fälschungen kommen vor:** Kaufe bei einem seriösen Händler. Eine aufgedruckte Kapazität ist kein Echtheitstest.

## Dauerbetrieb und Schreiblast

Für erste Übungen ist keine besondere Spezialkarte nötig. Wenn der Pi jedoch dauerhaft läuft, häufig protokolliert oder regelmäßig Daten aufzeichnet, lohnt sich ein genauerer Blick auf die Schreiblast:

- Schreibe Rosbags und große Datenmengen nach Möglichkeit auf ein externes Laufwerk.
- Eine **High-Endurance-Karte** ist für häufige Schreibvorgänge ausgelegt und kann bei entsprechendem Einsatz sinnvoll sein. Sie ersetzt kein Backup.
- Erstelle ein Image oder eine andere Sicherung eines fertig eingerichteten Systems und bewahre wichtige Projektdateien zusätzlich separat auf.

## Wann ist eine SSD sinnvoll?

Eine SSD kann die Speicherkarte bei vielen Schreibzugriffen entlasten und bietet häufig mehr Platz sowie bessere Leistung bei anhaltender I/O-Last. Sie kostet aber mehr und kann einen Adapter, ein Zusatzboard oder eine passende Stromversorgung erfordern. Eine SSD ist nicht automatisch ausfallsicherer; auch sie braucht Backups.

Welche SSD sich anschließen und davon booten lässt, hängt vom Raspberry-Pi-Modell und der Konfiguration ab. Beim Raspberry Pi 5 ist der Anschluss eines NVMe-Laufwerks über PCIe möglich; dafür wird passende Zusatzhardware benötigt. Prüfe vor dem Kauf die Dokumentation für dein konkretes Pi-Modell. Für den Einstieg mit kleinen Projekten bleibt eine microSD-Karte meist die einfachere und günstigere Wahl.

## Einkaufsliste für den Einstieg

- microSD, **32 GB** als Preis-Nutzen-Kompromiss
- **A1** als sinnvolle Orientierung für kleine Zugriffe
- **Class 10** oder **U1** für mindestens 10 MB/s sequenzielles Schreiben
- Marke und seriöser Händler statt vermeintlicher Schnäppchen unbekannter Herkunft
- Optional: größere Karte, wenn du umfangreichere Projekte oder Aufzeichnungen planst
- Optional: High Endurance bei dauerhaft hoher Schreiblast

## Glossar

- **A1/A2 (Application Performance Class):** Kennzeichnet Mindestwerte für zufällige Lese- und Schreibzugriffe sowie sequenzielles Schreiben.
- **Class 10 (C10):** Speed Class mit mindestens 10 MB/s sequenzieller Schreibleistung unter Standardbedingungen.
- **High Endurance:** Bezeichnung für Speicherkarten, die für häufige Schreibvorgänge ausgelegt sind.
- **Image:** Abbild eines Datenträgers, das sich zum Sichern und Wiederherstellen verwenden lässt.
- **IOPS:** Ein-/Ausgabeoperationen pro Sekunde; hier die Anzahl kleiner zufälliger Lese- oder Schreibzugriffe.
- **NVMe:** Speicherprotokoll für schnelle SSDs, das beim Raspberry Pi 5 über PCIe angebunden werden kann.
- **Rosbag:** Aufzeichnung von ROS-2-Nachrichten.
- **SDHC / SDXC:** Kartenstandards für mehr als 2 bis 32 GB beziehungsweise mehr als 32 GB bis 2 TB.
- **Sequenziell:** Zugriff auf große, zusammenhängende Datenblöcke.
- **U1 (UHS Speed Class 1):** Speed Class mit mindestens 10 MB/s sequenzieller Schreibleistung unter Standardbedingungen.
- **Workspace:** Arbeitsverzeichnis für eigene ROS-2-Projekte und Pakete.

## Weiterführende Informationen

- [SD Association: Kapazitäten und SD-Kartentypen](https://www.sdcard.org/developers/sd-standard-overview/capacity-sd-sdhc-sdxc-sduc/)
- [SD Association: Application Performance Class](https://www.sdcard.org/developers/sd-standard-overview/application-performance-class/)
- [Raspberry Pi: NVMe-Startmedien](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#nvme-boot)
- [SD-Karte in VirtualBox für den Raspberry Pi Imager verwenden](../../sd-karte-virtualbox.md)

**Schlagworte:** Raspberry Pi, microSD, ROS 2, Raspberry Pi OS Lite, SDHC, SDXC, Speed Class, Application Performance Class, A1, A2, UHS, High Endurance, Image, Backup, Rosbag, Workspace, NVMe
