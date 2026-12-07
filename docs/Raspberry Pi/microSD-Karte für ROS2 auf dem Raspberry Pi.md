# microSD-Karte für ROS 2 auf dem Raspberry Pi: 32 oder 64 GB

Auf deinem Raspberry Pi liegen Betriebssystem, ROS 2, Container-Images und Projektdaten. Die Speicherkarte muss also mehr leisten, als nur ein paar Dateien aufzunehmen. Die gute Nachricht: Für kleine native ROS-2-Übungen reicht eine günstige Karte. Die weniger gute: Docker und Builds füllen sie schneller, als die Packung vermuten lässt.

Hier geht es um die Auswahl des Speichermediums, nicht um eine Installationsanleitung. Alle Empfehlungen setzen einen **64-Bit-Host** voraus. Der Schwerpunkt liegt auf **ROS 2 Jazzy** (einer ROS-2-Version) mit **Docker** (einer Plattform für Container) auf Raspberry Pi 3B+ bis 5. Die offiziellen ROS-Docker-Images für Jazzy gibt es für arm64 (64-Bit-ARM-Prozessoren). Angaben zu Docker-Image-Größen sind Momentaufnahmen und können sich ändern.

## Die Kurzfassung

- **Native Installation, kleine Projekte:** 32 GB, Class 10 und A1 sind ein günstiger Einstieg.
- **ROS 2 Jazzy in Docker, mehrere Images oder eigene Builds:** Nimm lieber **64 GB oder mehr**. 32 GB können für ein kleines Setup reichen, lassen aber wenig Reserve.
- **Lange Rosbags (Aufzeichnungen von ROS-2-Nachrichten) oder dauerhafte Schreiblast:** Nutze nach Möglichkeit ein externes Laufwerk oder eine High-Endurance-Karte und sichere deine Daten zusätzlich.

Achte auf eine Karte eines Markenherstellers und kaufe bei einem seriösen Händler. Eine bestimmte Kapazität oder Geschwindigkeitsklasse garantiert weder, dass jedes Projekt darauf passt, noch dass die Karte nicht ausfällt.

## Warum Docker und Jazzy mehr Platz brauchen

Ein Docker-Image ist eine Vorlage für einen Container. Ein Container ist eine abgegrenzte Laufzeitumgebung für Software. Images, Container-Daten und dein eigener Workspace (Arbeitsverzeichnis für ROS-2-Projekte und Pakete) belegen Platz auf dem Pi. Beim Bauen aus dem Quellcode kommen Zwischen- und Ergebnisdateien hinzu. Docker speichert außerdem Images und Änderungen an Containern auf dem Datenträger des Pi.

Die offiziellen ROS-Docker-Images für Jazzy werden auch für **arm64** angeboten. Laut Docker Hub lag die komprimierte Größe des Images `ros:jazzy-ros-core` zum Abruf am 7. Dezember 2026 bei rund **154 MB**, die von `ros:jazzy-ros-base` bei rund **288 MB** (dezimal gerechnet). Das entspricht rund 147 beziehungsweise 274 MiB; `df -h` zeigt Größen üblicherweise in binären Einheiten an. Nach dem Herunterladen benötigen die entpackten Images mehr Platz. Dazu kommen weitere Images, Container-Daten, Updates und deine Projekte. Die Zahlen sind keine Prognose für den Gesamtbedarf – Docker bewahrt gern mehr auf, als man gerade im Blick hat.

Für erste native Übungen und wenige Container ist eine 32-GB-Karte noch ein vernünftiger Einstieg. Wenn du Jazzy regelmäßig in Docker nutzt, Images wechselst oder selbst baust, gibt dir eine 64-GB-Karte deutlich mehr Luft. Miss den freien Platz nach der Einrichtung und zwischendurch mit `df -h`.

> **Achtung:** Die offiziellen Jazzy-Images für den Raspberry Pi sind arm64-Images. Für dieses Setup brauchst du deshalb einen 64-Bit-Host.

## Betriebssystem und Pi-Modell

Laut der [ROS-2-Jazzy-Anleitung](https://docs.ros.org/en/jazzy/How-To-Guides/Installing-on-Raspberry-Pi.html) kannst du Raspberry Pi OS 64-bit mit ROS 2 in einem Ubuntu-Container nutzen. Für Jazzy ist Ubuntu 24.04 auf arm64 eine Tier-1-Plattform, also ein besonders gründlich getestetes Zielsystem. Raspberry Pi OS basiert auf Debian, das in der ROS-2-Plattformübersicht für Jazzy nur Tier 3 erhält: Es wird weniger umfassend getestet. Ein Container liefert ein passendes Ubuntu-Userspace (Programme und Systembibliotheken außerhalb des Kernels), ersetzt aber nicht den Kernel des Host-Systems.

Der Pi 3B+ hat **1 GB RAM**. RAM (Arbeitsspeicher) ist nicht derselbe Speicher wie der Platz auf der microSD-Karte. Ein 64-Bit-Docker-Setup ist dort für leichte Versuche möglich, wegen des knappen Arbeitsspeichers aber nur begrenzt praktikabel. Für Builds oder mehrere gleichzeitig aktive ROS-Knoten ist ein Pi 4 oder 5 mit mehr Arbeitsspeicher die bessere Wahl. Mehr Speicherplatz auf der Karte löst keinen RAM-Mangel – das wäre auch zu einfach.

## SDHC oder SDXC?

SDHC bezeichnet Karten mit **mehr als 2 GB bis einschließlich 32 GB**. SDXC beginnt bei **mehr als 32 GB** und reicht bis 2 TB. Eine Karte mit genau 32 GB ist also SDHC; eine 64-GB-Karte ist SDXC.

Raspberry Pi-Computer mit microSD-Steckplatz verwenden microSDHC- beziehungsweise microSDXC-Karten. Bei einer größeren Karte müssen auch Kartenleser und verwendete Werkzeuge den Kartentyp unterstützen.

```text
Karte (32 oder 64 GB)
├── Betriebssystem und ROS 2
├── Docker-Images und Container-Daten
├── Workspace und Build-Dateien
└── Freier Platz für Projekte und Aufzeichnungen
```

Die gesamte aufgedruckte Kapazität steht nicht für eigene Dateien zur Verfügung: System und Partitionen belegen Platz, und Betriebssysteme zeigen die nutzbare Kapazität oft kleiner an. Prüfe den tatsächlichen freien Speicher mit `df -h`.

## Die Kennzeichnungen verstehen

### Class 10 und U1

**Class 10 (C10)** und **U1** sind Geschwindigkeitsklassen für mindestens 10 MB/s sequenzielles Schreiben – also für größere, zusammenhängende Datenblöcke. Die Kennzeichnungen gehören zu verschiedenen Klassen und haben unterschiedliche Prüfbedingungen. Eine Karte kann beide Logos tragen.

Für ein Betriebssystem sagt sequenzielle Schreibleistung allein wenig darüber aus, wie schnell viele kleine Dateien geöffnet und geschrieben werden. Genau solche Zugriffe treten im Alltag und beim Bauen von Software auf.

### A1 und A2

Die **Application Performance Class** beschreibt Mindestwerte für zufällige Zugriffe in kleinen Blöcken und zusätzlich eine sequenzielle Schreibleistung:

| Klasse | Zufälliges Lesen | Zufälliges Schreiben | Sequenzielles Schreiben |
|---|---:|---:|---:|
| A1 | mindestens 1.500 IOPS | mindestens 500 IOPS | mindestens 10 MB/s |
| A2 | mindestens 4.000 IOPS | mindestens 2.000 IOPS | mindestens 10 MB/s |

**IOPS** zählt einzelne Ein-/Ausgabezugriffe pro Sekunde. Das sind standardisierte Mindestwerte unter festgelegten Messbedingungen, keine Garantie für eine bestimmte gefühlte Geschwindigkeit im Pi.

A1 ist eine gute Orientierung für einen günstigen Einstieg. A2 kann schneller sein, aber die A2-Leistung gibt es nur mit einer A2-Karte **und** einem A2-fähigen Host. Raspberry Pi nennt für seine eigene A2-Karte Leistungswerte auf Pi 4 und Pi 5. Laut Raspberry Pi unterstützt der Pi 5 außerdem Command Queueing. Das heißt nicht, dass dort jede A2-Karte ihre Höchstwerte erreicht. Wenn du ein anderes Pi-Modell hast, prüfe dessen Dokumentation.

> **Merke:** C10/U1 geben vor allem einen Mindestwert für sequenzielles Schreiben an. A1/A2 liefern zusätzliche Anhaltspunkte für viele kleine Zugriffe – für ein Betriebssystem meist die interessantere Kennzahl.

## Schreiblast, Backups und SSD

Für erste Übungen brauchst du keine Spezialkarte. Läuft dein Pi dauerhaft, protokolliert häufig oder zeichnet regelmäßig Daten auf, achte stärker auf Schreiblast und Sicherung:

- Schreibe große Rosbags und Datensätze nach Möglichkeit auf ein externes Laufwerk.
- Eine **High-Endurance-Karte** ist für häufige Schreibvorgänge ausgelegt und kann bei hoher Schreiblast sinnvoll sein. Sie ersetzt kein Backup.
- Sichere wichtige Projektdateien separat. Ein Image des fertig eingerichteten Systems kann die Wiederherstellung erleichtern.

Eine SSD bietet oft mehr Platz und kann bei anhaltender Ein-/Ausgabelast schneller sein. Sie kostet mehr und benötigt je nach Modell Adapter, Zusatzboard oder passende Stromversorgung. Auch eine SSD ist nicht ausfallsicher.

Beim Raspberry Pi 5 kannst du ein NVMe-Laufwerk über PCIe mit passender Zusatzhardware anschließen. Prüfe vor dem Kauf die Dokumentation für dein konkretes Pi-Modell und die benötigte Zusatzhardware. Für kleine Projekte bleibt microSD meist einfacher und günstiger.

## Einkaufsliste

- **32 GB**, wenn du ROS 2 nativ und mit kleinen Projekten startest.
- **64 GB oder mehr**, wenn du Jazzy in Docker nutzt, Images wechselst oder selbst baust.
- **A1** als sinnvolle Orientierung für viele kleine Zugriffe.
- **Class 10 oder U1** für mindestens 10 MB/s sequenzielles Schreiben.
- Marke und seriöser Händler statt eines vermeintlichen Schnäppchens unbekannter Herkunft.
- Optional: High Endurance bei dauerhaft hoher Schreiblast; SSD bei großem Speicherbedarf oder anhaltender I/O-Last.

## Fazit

Für native Einstiegsprojekte ist eine Markenkarte mit **32 GB, Class 10 und A1** ein vernünftiger Kompromiss. Planst du ROS 2 Jazzy in Docker, Builds oder mehrere Images ein, nimm **64 GB**. Kontrolliere den freien Speicher mit `df -h` und sichere deine Projekte separat. Der Aufdruck ist keine Backup-Strategie.

## Glossar

- **A1/A2 (Application Performance Class):** Kennzeichnet Mindestwerte für zufällige Lese- und Schreibzugriffe sowie sequenzielles Schreiben.
- **Class 10 (C10):** Speed Class mit mindestens 10 MB/s sequenzieller Schreibleistung unter Standardbedingungen.
- **Command Queueing:** Funktion, die mehrere Speicherzugriffe effizienter organisieren kann; A2-Leistung erfordert Unterstützung durch Karte und Host.
- **Container:** Abgegrenzte Laufzeitumgebung für Software, die unter anderem Dateisystem und Prozesse kapselt.
- **Container-Image:** Vorlage, aus der ein Container startet.
- **High Endurance:** Bezeichnung für Speicherkarten, die für häufige Schreibvorgänge ausgelegt sind.
- **IOPS:** Ein-/Ausgabeoperationen pro Sekunde; hier die Anzahl kleiner zufälliger Lese- oder Schreibzugriffe.
- **Karten-Image:** Abbild einer ganzen Speicherkarte, das zur Sicherung oder Wiederherstellung dient.
- **NVMe:** Speicherprotokoll für schnelle SSDs, das beim Raspberry Pi 5 über PCIe angebunden werden kann.
- **Rosbag:** Aufzeichnung von ROS-2-Nachrichten.
- **SDHC / SDXC:** Kartenstandards für mehr als 2 bis einschließlich 32 GB beziehungsweise mehr als 32 GB bis 2 TB.
- **Sequenziell:** Zugriff auf große, zusammenhängende Datenblöcke.
- **Tier 1 / Tier 3:** ROS-2-Plattformstufen; Tier 1 wird umfassend getestet, Tier 3 ist community-unterstützt und weniger umfassend getestet.
- **U1 (UHS Speed Class 1):** Speed Class mit mindestens 10 MB/s sequenzieller Schreibleistung unter Standardbedingungen.
- **Userspace:** Betriebssystembereiche und Programme außerhalb des Kernels.
- **Workspace:** Arbeitsverzeichnis für eigene ROS-2-Projekte und Pakete.

## Weiterführende Informationen

- [SD Association: Kapazitäten und SD-Kartentypen](https://www.sdcard.org/developers/sd-standard-overview/capacity-sd-sdhc-sdxc-sduc/)
- [SD Association: Application Performance Class](https://www.sdcard.org/developers/sd-standard-overview/application-performance-class/)
- [ROS 2 Jazzy: ROS 2 auf dem Raspberry Pi](https://docs.ros.org/en/jazzy/How-To-Guides/Installing-on-Raspberry-Pi.html)
- [ROS 2 Jazzy: Plattformen und Tier-Stufen (REP 2000)](https://reps.openrobotics.org/rep-2000/)
- [Offizielles ROS-Docker-Image auf Docker Hub](https://hub.docker.com/_/ros)
- [Raspberry Pi: SD-Karten](https://www.raspberrypi.com/documentation/accessories/sd-cards.html)
- [Raspberry Pi: Modellübersicht und Arbeitsspeicher](https://www.raspberrypi.com/documentation/computers/sbcs.html)
- [Raspberry Pi: Leistungsdaten der offiziellen A2-microSD-Karte](https://pip-assets.raspberrypi.com/categories/1270-sd-card/documents/RP-008381-DS-1-sd-card-product-brief.pdf)
- [Raspberry Pi: NVMe-Startmedien](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#nvme-ssd-boot)

**Schlagworte:** Raspberry Pi, microSD, ROS 2 Jazzy, Docker, 64-Bit, SDHC, SDXC, Class 10, U1, A1, A2, High Endurance, NVMe, Rosbag
