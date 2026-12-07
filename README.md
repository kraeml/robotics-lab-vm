# Robotik-Entwicklungsumgebung

Eine fertig eingerichtete virtuelle Maschine (VM) für Robotik-Software.
Sie enthält Ubuntu, ROS 2, eine Entwicklungsumgebung im Browser und
Werkzeuge zum Programmieren von Arduino/ESP32-Boards.

Diese Anleitung richtet sich an Personen **ohne Vorerfahrung** mit Git,
Vagrant oder ROS 2. Du brauchst nur die Schritte weiter unten zu befolgen.

---

## Schnellstart (für Erfahrene)

```bash
git clone https://github.com/kraeml/robotics-lab-vm.git
cd robotics-lab-vm
vagrant up
```

Danach: code-server unter `http://192.168.33.10:8080` (Passwort:
`change_me`), Terminal-Zugriff siehe „Terminal-Zugriff in der VM"
unten, Notebooks-Material siehe „Ordnerstruktur".

---

## Was du am Ende hast

Nach der Einrichtung läuft auf deinem Rechner eine virtuelle Maschine mit:

| Werkzeug | Zweck | Adresse |
|---|---|---|
| Ubuntu 24.04 Desktop | Grafische Arbeitsumgebung (deutsch) | im VM-Fenster |
| ROS 2 Jazzy | Robotik-Framework, Befehle `ros2`, `colcon` | Terminal in der VM |
| code-server | VS Code im Webbrowser | `http://192.168.33.10:8080` |
| JupyterLab | Python-/ROS-Notebooks im Webbrowser | `http://192.168.33.10:8888` |
| PlatformIO | Programmieren & Flashen von Arduino/ESP32/STM32 | in code-server integriert |

Alle Werkzeuge sind bereits in der VM-Vorlage (der „Box") enthalten.
Es findet keine zusätzliche Software-Installation statt – nach dem
Start ist alles einsatzbereit.

Eine **virtuelle Maschine (VM)** ist ein simulierter Computer, der als
Programm auf deinem echten Rechner läuft. Du kannst sie starten, benutzen
und wieder löschen, ohne dass sich etwas an deinem eigentlichen System
ändert.

---

## Voraussetzungen

Du brauchst drei Programme (plus ein optionales) auf deinem Rechner.
Alle sind kostenlos und laufen unter Windows, macOS und Linux.

1. **[VirtualBox](https://www.virtualbox.org/wiki/Downloads)**
   Führt die virtuelle Maschine aus.

2. **[Vagrant](https://developer.hashicorp.com/vagrant/downloads)**
   Startet und konfiguriert die VM automatisch anhand einer Textdatei
   (dem sogenannten `Vagrantfile`, das in diesem Repository liegt).

3. **[Git](https://git-scm.com/downloads)**
   Lädt dieses Repository herunter (Vorgang: „klonen").

4. **Optional: VirtualBox Extension Pack** (gleiche Version wie
   VirtualBox!) – nur nötig, wenn du Arduino/ESP32-Boards per USB an
   die VM durchreichen willst, um sie zu flashen. Für den normalen
   Betrieb ist es nicht erforderlich.

**Systemvoraussetzungen des Rechners:** mindestens 8–10 GB freier
Arbeitsspeicher und ausreichend Festplattenplatz (mehrere zehn GB),
da die VM eine komplette Ubuntu-Installation enthält.

---

## Installation

### 1. Repository klonen

Öffne ein Terminal (Windows: „Git Bash", das mit Git installiert wurde)
und gib ein:

```bash
git clone https://github.com/kraeml/robotics-lab-vm.git
cd robotics-lab-vm
```

Falls du Git nicht per Kommandozeile nutzen möchtest: Auf der
Repository-Seite gibt es einen Button „Code" → „Download ZIP". Entpacke
die ZIP-Datei anschließend an einem Ort deiner Wahl.

**Hinweis:** Diese Methode ist umständlicher – du bekommst keine
Aktualisierungen mit, und `vagrant up` funktioniert nur, wenn du die
ZIP-Datei vollständig entpackt hast. Git ist die bessere Wahl.

### 2. VM starten

```bash
vagrant up
```

Beim ersten Start passiert Folgendes automatisch:

- Die VM-Vorlage („Box") wird heruntergeladen (mehrere GB, je nach
  Internetverbindung dauert das etwas).
- Die VM wird erstellt und gestartet.

Das kann bei der ersten Ausführung **einige Minuten** dauern, je nach
Internetverbindung. Anschließend öffnet sich ein Fenster mit dem
Ubuntu-Desktop.

### 3. Zugangsdaten ablesen

Am Ende jedes Starts zeigt das Terminal eine Übersicht mit den
Zugangsadressen für den Browser:

```txt
╔═══════════════════════════════════════════════════════════╗
║   code-server (VS Code im Browser)                        ║
║     Adresse:  http://192.168.33.10:8080                   ║
║     Passwort: change_me                                   ║
║                                                           ║
║   JupyterLab (Python-/ROS-Notebooks)                      ║
║     Adresse:  http://192.168.33.10:8888                   ║
║     Login:    ohne Passwort (nur im Heimnetz nutzen!)     ║
║                                                           ║
║   Terminal:   vagrant ssh (oder Terminal in code-server)  ║
║                                                           ║
║   Arbeiten:   ~/workspace · Material: ~/notebooks (Kopie) ║
╚═══════════════════════════════════════════════════════════╝
```

Diese Übersicht erscheint bei **jedem** Start der VM erneut, nicht nur
beim ersten Mal.

---

## Ergebnis prüfen

- Im geöffneten VM-Fenster siehst du einen Ubuntu-Desktop. Am
  Anmeldebildschirm meldest du dich mit dem Benutzer `vagrant` und dem
  Passwort `vagrant` an.
- Öffne im Browser deines **Host-Rechners** (nicht in der VM!) die
  Adresse `http://192.168.33.10:8080` → code-server sollte laden und
  nach dem Passwort `change_me` fragen.
- Öffne zusätzlich `http://192.168.33.10:8888` → JupyterLab sollte
  ohne Anmeldung laden.

---

## Terminal-Zugriff in der VM

Es gibt zwei Wege, in der VM mit einem Terminal zu arbeiten:

### Weg 1: Terminal in code-server (empfohlen)

Öffne `http://192.168.33.10:8080` im Browser und starte ein Terminal:

- Tastenkürzel: ``Strg + ` `` (Backtick)
- oder Menü oben links → **Terminal** → **New Terminal**

Das Terminal läuft direkt in der VM – ROS 2 ist dort bereits aktiviert,
du kannst also sofort `ros2` und `colcon` benutzen (siehe
„Erste Schritte in der VM" unten).

### Weg 2: SSH mit `vagrant ssh`

Öffne das Terminal deines **Host-Rechners** im Repository-Ordner
(Windows: „Git Bash") und gib ein:

```bash
vagrant ssh
```

Du befindest dich nun als Benutzer `vagrant` in der VM – auch hier ist
die ROS-2-Umgebung vorbereitet (`echo $ROS_DISTRO` zeigt `jazzy`).
Verlassen mit `exit` oder **Strg + D**.

> **Hinweis:** `vagrant ssh` immer im Repository-Ordner ausführen –
> Vagrant findet die VM über das dort liegende `Vagrantfile`.

*(Direkt im Ubuntu-Desktop der VM gibt es ebenfalls ein Terminal –
für die Arbeit ist einer der beiden Wege oben aber bequemer.)*

---

## Ordnerstruktur

Das Repository enthält drei Ordner, die in der VM wie folgt landen:

| Ordner im Repo | In der VM | Zweck |
|---|---|---|
| `notebooks/` | Kopie unter `~/notebooks` | Jupyter-Notebooks (Unterrichtsmaterial) |
| `examples/` | `/vagrant/examples` | Vorgefertigte ROS-Projekte zum Kopieren |
| `workspace/` | `~/workspace` (geteilt) | Dein eigener Arbeitsbereich |

**Notebooks ausführen, ohne das Git zu berühren:** Das Material wird
über Git verteilt, aber nicht im Repository bearbeitet – sonst würde
jede Änderung im Git auftauchen, auch nur das bloße Ausführen eines
Notebooks. Lege deshalb einmal eine Arbeitskopie an:

```bash
mkdir -p ~/notebooks && cp -a /vagrant/notebooks/. ~/notebooks/
```

Notebooks öffnest und führst du danach unter `~/notebooks` aus; eigenes
oder verändertes Material gehört nach `~/workspace`. Nach einem
`git pull` auf dem Host-Rechner genügt es, denselben Befehl zu
wiederholen – er aktualisiert die Kopie (überschreibt dabei Änderungen
unter `~/notebooks`).

**Eigene ROS-Projekte:** kommen nach `~/workspace/src` (siehe
„Erste Schritte in der VM" unten). Der Ordner ist mit deinem Rechner
geteilt, bleibt aber über die `.gitignore` vollständig außen vor –
deine Projekte und Build-Artefakte landen nicht im Repository. colcon
in geteilten Ordnern ist etwas langsamer; für größere Projekte lohnt
sich ein nicht geteilter Workspace direkt in der VM (z. B. `~/ros2_ws`).

**Vorgefertigte ROS-Projekte:** Pakete aus `examples/` vor dem Bauen
nach `~/workspace/src/` kopieren, z. B.:

```bash
cp -a /vagrant/examples/mein_beispiel ~/workspace/src/
```

**Nach Repo-Updates:** Hat sich das `Vagrantfile` geändert, einmal
`vagrant reload` ausführen.

---

## Erste Schritte in der VM

Öffne ein Terminal in der VM (siehe „Terminal-Zugriff in der VM" oben)
und probiere aus:

**ROS 2 testen:**

```bash
ros2 topic list                  # aktive ROS-Themen anzeigen
ros2 run demo_nodes_cpp talker   # Demo-Sender starten
ros2 topic echo /chatter         # Nachrichten live mitlesen (neues Terminal)
```

**Eigenes ROS-Paket anlegen:**

```bash
mkdir -p ~/workspace/src && cd ~/workspace/src
ros2 pkg create mein_paket --build-type ament_python
cd ~/workspace && colcon build && source install/setup.bash
```

`colcon` ist das Build-Werkzeug von ROS 2 – es übersetzt und verlinkt
deine Pakete.

**Mikrocontroller programmieren (PlatformIO):**

- In code-server: Seitenleiste → PlatformIO-Symbol → „New Project"
- Oder im Terminal: `pio init --board uno && pio run`
- Zum Flashen muss das Board per USB an die VM durchgereicht werden
  (siehe Abschnitt „USB-Geräte durchreichen" unten).

---

## Nützliche Befehle

Alle Befehle werden im Terminal deines **Host-Rechners** im
Repository-Ordner ausgeführt (nicht in der VM):

| Befehl | Wirkung |
|---|---|
| `vagrant up` | VM starten (oder fortsetzen) |
| `vagrant ssh` | Terminal-Zugriff auf die VM per Kommandozeile |
| `vagrant suspend` | VM einfrieren – schnelles Fortsetzen später |
| `vagrant halt` | VM sauber herunterfahren |
| `vagrant destroy` | VM vollständig löschen (die Box selbst bleibt erhalten) |
| `vagrant reload` | VM neu starten (z. B. nach Änderungen am Vagrantfile) |

### Speicherplatz der VM (`DISK_SIZE`)

Die virtuelle Festplatte ist standardmäßig auf **64 GB** ausgelegt
(die Box belegt davon ~18 GB; der Host belegt den Platz erst, wenn die
VM ihn tatsächlich beschreibt). Auf Rechnern mit wenig Festplattenplatz
lässt sich die Größe beim Start anpassen:

```bash
DISK_SIZE=40GB vagrant up
```

Zulässige Werte sind Zahlen mit den Endungen `GB` oder `MB`
(z. B. `64GB`, `100GB`, `512MB`).

---

## USB-Geräte durchreichen (Arduino, ESP32, ST-Link)

Um ein Board zu flashen, muss es der VM als USB-Gerät zugewiesen
werden:

1. VirtualBox Extension Pack installieren (gleiche Version wie
   VirtualBox, siehe oben).
2. VM-Fenster öffnen → Menü „Geräte" → „USB" → dein Board auswählen.
3. In der VM sollte das Board nun z. B. unter `/dev/ttyUSB0` oder
   `/dev/ttyACM0` erscheinen.

Falls das Board nicht erscheint: prüfe, ob das Extension Pack korrekt
installiert ist (`vagrant halt` und `vagrant up` nach der Installation
wiederholen).

---

## Rückgängigmachen / Aufräumen

- **VM anhalten, Daten bleiben erhalten:** `vagrant halt`
- **VM vollständig entfernen:** `vagrant destroy` (danach mit
  `vagrant up` wieder neu erstellbar)
- **Auch die heruntergeladene Box entfernen:**
  `vagrant box remove ubuntu-2404-desktop`
- **Repository entfernen:** Ordner einfach löschen, nachdem die VM
  zerstört wurde.

---

## Häufige Probleme

- **`vagrant up` bricht ab mit „A VirtualBox machine with the name
  'robotics' already exists":** In VirtualBox existiert bereits eine
  Maschine mit dem Namen `robotics` – meist ein Überbleibsel einer
  früheren Installation (z. B. nach einem gelöschten `.vagrant`-Ordner
  oder einer zweiten Kopie des Repositories). Vagrant kann die neue VM
  nicht unter demselben Namen anlegen. Zwei Wege, die alte Maschine zu
  entfernen:

  **Weg 1 – Kommandozeile (empfohlen):**

  1. Vorhandene Maschinen anzeigen:

     ```bash
     VBoxManage list vms
     ```

  2. Alte Maschine löschen (Achtung: entfernt auch ihre virtuelle
     Festplatte!):

     ```bash
     VBoxManage unregistervm "robotics" --delete
     ```

  3. Erneut `vagrant up` ausführen.

  Liegen in der alten Maschine noch wichtige Daten, so benenne sie
  stattdessen in Schritt 2 um (auf einen freien Namen wie
  `robotics-alt`) und führe danach ebenfalls `vagrant up` aus:

  ```bash
  VBoxManage modifyvm "robotics" --name robotics-alt
  ```

  **Weg 2 – VirtualBox-GUI:**

  1. VirtualBox-Manager öffnen und die Maschine **robotics**
     auswählen.
  2. Rechtsklick → **Entfernen…** → „Alle Dateien löschen". Sollen die
     Daten erhalten bleiben, vorher per Rechtsklick in
     **robotics-alt** umbenennen und sie später entfernen.
  3. Erneut `vagrant up` ausführen.

  **Aufräumen:** Anschließend tote Vagrant-Einträge mit
  `vagrant global-status --prune` bereinigen. Reste von
  fehlgeschlagenen Importen erkennst du in `VBoxManage list vms` an
  automatisch vergebenen Namen wie `ubuntu-2404-desktop 1_…` – auch
  sie lassen sich mit `VBoxManage unregistervm "<Name>" --delete`
  entfernen.
- **`vagrant up` bricht mit einem Netzwerkfehler ab:** meist liegt es
  am Download der Box – Internetverbindung prüfen und erneut
  versuchen.
- **VM-Fenster bleibt schwarz oder friert ein:** in den
  BIOS/UEFI-Einstellungen deines Rechners prüfen, ob
  Virtualisierung (Intel VT-x / AMD-V) aktiviert ist.
- **Windows: Fehler wie `VT-x is not available` oder `VERR_VMX_NO_VMX`:**
  Hyper-V (z. B. durch WSL2, Docker Desktop oder „Windows-Sandbox")
  belegt die Virtualisierung. Abhilfe: in der Eingabeaufforderung als
  Administrator `bcdedit /set hypervisorlaunchtype off` ausführen und
  neu starten (rückgängig mit `bcdedit /set hypervisorlaunchtype auto`).
- **Browser-Adressen sind nicht erreichbar:** prüfen, ob die VM
  vollständig gestartet ist (Zugangsdaten-Übersicht im Terminal muss
  erschienen sein), und ob eine Firewall den Zugriff blockiert.

---

## Sicherheitshinweis

Diese Umgebung ist für den Einsatz im **eigenen, vertrauenswürdigen
Netzwerk** (z. B. zu Hause oder im Schulnetz) gedacht:

- code-server nutzt das Standardpasswort `change_me` – bitte ändern:
  In der VM (z. B. per `vagrant ssh`) die Datei
  `~/.config/code-server/config.yaml` öffnen, unter `password:` ein
  eigenes Passwort eintragen und den Dienst neu starten:
  `sudo systemctl restart code-server@vagrant`
- JupyterLab läuft ganz ohne Passwort.

Bevor du die VM in einem Netzwerk mit fremdem Zugriff (z. B. offenes
WLAN, Internet) betreibst, lies unbedingt die Datei
[INTERNET-ACCESS](INTERNET-ACCESS.md) im Repository.

---

## Weitere Dokumentation

- [Unterrichtskonzept](unterrichtskonzept.md) – Wie die Lab-VM als
  Grundlage für projektorientierten IT-Unterricht (VM, Raspberry Pi,
  STM32, ROS 2) aufgebaut und in Phasen gegliedert werden kann.
- [SD-Karte in VirtualBox](sd-karte-virtualbox.md) – Eine SD-Karte
  (z. B. für den Raspberry Pi Imager) per USB-Reader in die VM
  durchreichen.
- [microSD-Karte für ROS 2 auf dem Raspberry Pi](docs/Raspberry%20Pi/microSD-Karte%20für%20ROS2%20auf%20dem%20Raspberry%20Pi.md)
  – Einstiegsempfehlung zu Kapazität, Geschwindigkeitsklassen und Schreiblast.
- [TODO-Board](todo.md) – Kanban-Board mit anstehenden Arbeiten und
  Hinweisen für Mitwirkende und KI-Agenten.
- [Changelog](CHANGELOG.md) – Alle nennenswerten Änderungen am Projekt.

---

## Lizenz

Dieses Repository steht unter der [MIT-Lizenz](LICENSE).
