# Vagrant-Boxen und Raspberry-Pi-Images versioniert verteilen

Hinweis: Dieser Text wurde mit Hilfe eines KI-Sprachmodells erstellt und überarbeitet. Faktenangaben wurden anhand der offiziellen Dokumentation von HashiCorp und Raspberry Pi stichprobenartig geprüft (Stand: 26.11.2026). Verantwortlich für den Inhalt: Michael Schaar.

## Worum es geht

In einer Werkstatt sollen mehrere Computer oder Raspberry Pis gleich eingerichtet sein. Wer jedes Gerät einzeln von Hand aufsetzt, braucht viel Zeit. Außerdem entstehen kleine Unterschiede, die später niemand mehr nachvollziehen kann. Besser ist eine **Vorlage**, die einmal gebaut und dann an alle verteilt wird.

Dieser Artikel behandelt zwei Arten solcher Vorlagen:

- Eine **Vagrant-Box** ist die Vorlage für eine virtuelle Maschine. Das ist ein simulierter Computer, der als Programm auf einem echten Computer läuft.
- Ein **Raspberry-Pi-OS-Image** ist eine Abbilddatei eines kompletten Betriebssystems. Man schreibt sie auf eine SD-Karte oder einen USB-Stick und startet damit einen Raspberry Pi.

In beiden Fällen gibt es zwei Dinge: eine große Datei mit dem eigentlichen Inhalt und eine kleine Beschreibung dazu. Die Beschreibung beantwortet Fragen wie: *Wie heißt die Vorlage? Welche Version ist es? Für welche Geräte ist sie gedacht? Wo liegt die Datei?* Vagrant und der Raspberry Pi Imager erwarten diese Beschreibung als **JSON-Datei**.

> **Merksatz:** Box oder Image sind die Ware. Die JSON-Datei ist der Lieferschein.

---

## Warum Versionsnummern nötig sind

Ein Beispiel: Am Montag entsteht Version 1.0 einer Vorlage für eine Steuerungssoftware. Am Donnerstag wird ein Fehler behoben, und es folgt Version 1.1.

Ohne klare Versionsnummer kann niemand sicher sagen,

- welche Vorlage auf einem Gerät gerade läuft,
- ob es schon eine neuere gibt,
- ob zwei Kollegen tatsächlich dieselbe verwenden.

Und wenn die neue Version Probleme macht? Dann muss man zur alten zurück. Das geht nur, wenn sie noch existiert.

Daraus folgt eine einfache Regel: **Eine freigegebene Version bekommt einen eindeutigen Namen und wird nie stillschweigend überschrieben.**

```text
Vagrant-Box:         steuerungs-test 1.0.0
                     steuerungs-test 1.1.0

Raspberry-Pi-Image:  pi-werkstatt 1.0.0
                     pi-werkstatt 1.1.0
```

Die Nummern folgen dem verbreiteten Schema *Hauptversion.Nebenversion.Korrektur* (englisch *major.minor.patch*, auch als Semantic Versioning (SemVer) bekannt). Die Hauptversion steigt bei inkompatiblen Änderungen, die Nebenversion bei neuen Funktionen, die Korrektur bei reinen Fehlerbehebungen. Beim Erhöhen einer Stelle springen die Stellen rechts davon auf 0: Auf `1.4.2` folgt `1.4.3`, `1.5.0` oder `2.0.0`. Vagrant erwartet Box-Versionen im Format `X.Y.Z` mit positiven Ganzzahlen; Vorabversionszusätze wie `1.5.0-beta` sind dort nicht zulässig. Was in Ihrer Werkstatt als „inkompatibel" gilt, legen Sie selbst fest und halten es schriftlich fest. Das Schema selbst ist zweitrangig. Entscheidend ist, dass sich jede Freigabe eindeutig wiederfinden lässt und nie überschrieben wird.

---

## JSON in fünf Minuten

JSON steht für *JavaScript Object Notation*. Trotz des Namens braucht man dafür kein JavaScript: Es ist ein sprachunabhängiges, textbasiertes **Datenformat** (standardisiert in RFC 8259), mit dem Programme Daten untereinander austauschen. Man nennt das **Serialisierung**: Strukturierte Daten werden in Text überführt und beim Empfänger wieder eingelesen (*Parsen*).

```json
{
  "name": "pi-werkstatt",
  "version": "1.0.0",
  "beschreibung": "Grundinstallation für die Werkstatt"
}
```

So liest man das Beispiel:

- Die geschweiften Klammern `{ }` umschließen ein **Objekt**, also eine Sammlung zusammengehöriger Angaben.
- `"name"` ist der **Schlüssel** (englisch *key*), die Bezeichnung des Feldes. `"pi-werkstatt"` ist der zugehörige **Wert** (*value*). Beide bilden ein **Schlüssel-Wert-Paar**, getrennt durch einen Doppelpunkt.
- Mehrere Paare trennt man durch Kommas.
- Eckige Klammern `[ ]` bilden ein **Array**, also eine geordnete Liste von Werten. Das Beispiel enthält keines, in Katalogdateien kommen sie häufig vor.

Als Werte sind Text (*String*), Zahl, `true`/`false`, `null`, Objekt und Array erlaubt.

Die **Syntax** ist streng. Schlüssel und Texte stehen in geraden doppelten Anführungszeichen. Nach dem letzten Eintrag folgt kein Komma. Kommentare wie `// Hinweis` kennt der Standard nicht.

Schon ein überzähliges Komma kann dazu führen, dass der **Parser** (das einlesende Programm) die ganze Datei ablehnt. Ein Mensch versteht trotzdem, was gemeint ist. Das Programm nicht.

**Häufiges Missverständnis:** JSON legt nur die *Schreibweise* fest, nicht den *Inhalt*. Welche Schlüssel vorkommen müssen und wie sie heißen, bestimmt jedes Programm selbst. Eine JSON-Datei für Vagrant ist daher für den Raspberry Pi Imager unbrauchbar, und umgekehrt.

---

## Was in eine Versionsbeschreibung gehört

Typische Angaben sind:

| Angabe | Wozu sie dient |
| --- | --- |
| Name | Kennzeichnet die Vorlage |
| Version | Unterscheidet die Freigaben |
| Beschreibung | Erklärt den Zweck |
| Download-Adresse | Sagt, wo die Datei liegt |
| Prüfsumme | Zeigt, ob die Datei vollständig und unverändert ist |
| Größe | Hilft bei Fortschrittsanzeige und Speicherplanung |
| Kompatibilität | Nennt Virtualisierungssoftware oder Pi-Modelle |
| Freigabedatum | Ordnet die Version zeitlich ein |

Nicht jedes Programm nutzt alle diese Felder, und jedes schreibt eigene Feldnamen vor.

Zur **Prüfsumme**: Sie ist eine Art Fingerabdruck einer Datei, berechnet nach einem festen Verfahren wie SHA-256. Ändert sich auch nur ein Bit der Datei, ergibt sich ein völlig anderer Wert. Stimmt die Prüfsumme nach dem Download nicht, ist die Datei beschädigt oder verändert.

Vagrant unterstützt laut Dokumentation die Verfahren `md5`, `sha1`, `sha256`, `sha384` und `sha512`. Verwenden Sie für Vagrant mindestens SHA-256; MD5 und SHA-1 gelten als veraltet. Beim Raspberry Pi Imager ist `extract_sha256` das vorgeschriebene Feld für den SHA-256-Wert des entpackten Images. Das optionale Feld `image_download_sha256` prüft zusätzlich die heruntergeladene Datei. Der Algorithmus ist im Imager-Format festgelegt.

Die Prüfsumme hat eine Grenze. Sie bestätigt nur, dass die Datei zur Beschreibung passt. Hat jemand Datei *und* Katalog manipuliert, fällt das nicht auf.

---

## Beispiel 1: eine Vagrant-Box verteilen

Vagrant ist ein Werkzeug von HashiCorp, das virtuelle Maschinen nach einer Vorlage erzeugt. Die eigentliche Virtualisierung übernimmt ein **Provider**, zum Beispiel VirtualBox, VMware oder libvirt. Eine Box enthält genau die Dateien, die dieser Provider braucht. Deshalb ist eine Box immer an einen bestimmten Provider gebunden.

Bei Vagrant gibt es zwei verschiedene JSON-Dateien. Sie werden oft verwechselt.

**Erstens die `metadata.json` in der Box.** Sie liegt im Box-Archiv selbst. Laut Dokumentation muss sie mindestens den Schlüssel `provider` enthalten. Über andere Versionen weiß sie nichts.

**Zweitens der Katalog außerhalb der Box.** Vagrant spricht auch hier von „Box-Metadaten“, was die Verwechslung erklärt. Diese Datei listet alle Versionen einer Box auf. Für jede Version und jeden Provider verweist sie auf eine Download-Adresse. So kann Vagrant feststellen, ob es eine neuere Version gibt.

```text
Katalog „steuerungs-test“
 ├── Version 1.0.0 → Provider virtualbox → Download-Adresse 1
 └── Version 1.1.0 → Provider virtualbox → Download-Adresse 2
```

Ersetzt jemand die Datei hinter Adresse 1 durch neuen Inhalt, glauben alle weiterhin, sie hätten 1.0.0. Technisch verhindert Vagrant das nicht. Es hilft nur die Regel, veröffentlichte Dateien nie zu ersetzen. Eine Prüfsumme im Katalog macht eine Änderung zumindest sichtbar.

### Optional für Fortgeschrittene: Aufbau des Vagrant-Katalogs

Der folgende Katalog orientiert sich am Beispiel der Vagrant-Dokumentation (Seite „Box Repository“):

```json
{
  "name": "werkstatt/steuerungs-test",
  "description": "Testumgebung für die Steuerungssoftware",
  "versions": [
    {
      "version": "1.0.0",
      "providers": [
        {
          "name": "virtualbox",
          "url": "https://beispiel.invalid/steuerungs-test-1.0.0.box",
          "checksum_type": "sha256",
          "checksum": "BEISPIEL_PRUEFSUMME",
          "architecture": "amd64",
          "default_architecture": true
        }
      ]
    }
  ]
}
```

Die Felder `architecture` und `default_architecture` gehören zur Unterstützung mehrerer Prozessorarchitekturen. Diese gibt es **ab Vagrant 2.4.0**. Damit lässt sich etwa dieselbe Box für Intel/AMD-Rechner (`amd64`) und ARM-Rechner anbieten. `default_architecture` sorgt dafür, dass auch ältere Vagrant-Versionen einen passenden Eintrag finden.

So nutzen Sie den Katalog:

- `vagrant box add` akzeptiert einen Dateipfad oder eine HTTP-Adresse zur Katalog-JSON.
- Im Vagrantfile begrenzt `config.vm.box_version` die verwendete Version. **Fehlt diese Angabe, wählt Vagrant beim Beziehen der Box die neueste verfügbare Version.**
- `config.vm.box_check_update` steht standardmäßig auf `true`. Vagrant prüft bei `vagrant up` auf Aktualisierungen und meldet sie; es lädt sie nicht automatisch herunter und ersetzt keine laufende virtuelle Maschine. `vagrant box update` lädt die neue Box herunter. Eine bereits laufende VM übernimmt sie erst, wenn die VM zerstört und neu erstellt wird.
- `config.vm.box_url` gibt an, wo die Box zu finden ist. Ob Sie hier direkt die Katalog-Adresse eintragen, sollten Sie mit Ihrer Vagrant-Version testen. Die Dokumentation beschreibt die Option nur allgemein.

---

## Beispiel 2: ein Raspberry-Pi-Image verteilen

Der **Raspberry Pi Imager** ist das offizielle Programm, um Images auf Speichermedien zu schreiben. Er bezieht seine Auswahlliste aus einer JSON-Datei, dem **Repository**. Statt der offiziellen Liste kann man ein eigenes Repository vorgeben. Das geht auf zwei Wegen:

- **In der Oberfläche:** *App Options → Content Repository → Edit*. Dort wählen Sie *Use custom file* für eine lokale JSON-Datei oder *Use custom URL* für eine Web-Adresse.
- **Beim Programmstart:** mit der Option `--repo`, zum Beispiel
  `rpi-imager --repo https://beispiel.invalid/pi-images.json`

Aktuell ist laut der offiziellen GitHub-Releaseseite Imager **v2.0.12** (Stand 26.11.2026). Menübezeichnungen können sich zwischen Versionen ändern.

Anders als bei Vagrant gibt es keine Datei *im* Image, die Versionsangaben enthält. Das Repository ist allein für die Auswahl zuständig. Es verweist auf die Image-Dateien, enthält sie aber nicht.

Ein Lernbeispiel, das bewusst *nicht* dem echten Imager-Format folgt:

```json
{
  "name": "Pi-Werkstatt",
  "version": "1.0.0",
  "beschreibung": "Grundsystem für den Werkstatt-Pi",
  "download_url": "https://beispiel.invalid/pi-werkstatt-1.0.0.img.xz",
  "sha256": "BEISPIEL_PRUEFSUMME",
  "kompatible_geraete": ["Raspberry Pi 4", "Raspberry Pi 5"]
}
```

Diese Datei würde Imager nicht verstehen. Sie zeigt nur, welche Art von Information in ein Repository gehört.

### Optional für Fortgeschrittene: Aufbau eines Imager-Repositorys

Das echte Format ist in der Schema-Dokumentation des Projekts beschrieben. Pflicht ist eine Liste `os_list`. Jeder Eintrag muss laut Dokumentation diese neun Felder enthalten: `name`, `description`, `icon`, `url`, `extract_size`, `extract_sha256`, `image_download_size`, `release_date` und `devices`.

```json
{
  "os_list": [
    {
      "name": "Pi-Werkstatt 1.0.0",
      "description": "Grundsystem für den Werkstatt-Pi",
      "icon": "https://beispiel.invalid/icons/pi-werkstatt.png",
      "url": "https://beispiel.invalid/pi-werkstatt-1.0.0.img.xz",
      "release_date": "2026-11-20",
      "extract_size": 0,
      "extract_sha256": "BEISPIEL_PRUEFSUMME_ENTPACKT",
      "image_download_size": 0,
      "image_download_sha256": "BEISPIEL_PRUEFSUMME_DOWNLOAD",
      "devices": ["pi4-64bit", "pi5-64bit"]
    }
  ]
}
```

Die Nullen bei den Größenangaben sind Platzhalter. Eingetragen wird die tatsächliche Größe in Byte.

Drei Unterschiede zu Vagrant fallen auf:

- **Zwei Prüfsummen:** `extract_sha256` gilt für das entpackte Image, `image_download_sha256` für die heruntergeladene Datei. Nur die erste ist Pflicht.
- **Kein Feld `version`:** Eine Versionsnummer kann im Anzeigenamen stehen; das Format führt sie aber nicht als eigenes Versionsfeld. Zusätzlich gibt es `release_date`. Das Feld `latest_version` im optionalen Block `imager` meint die Version des Imager-Programms, nicht die des Images. Soll die installierte Image-Version später überprüfbar sein, muss sie zusätzlich im Image selbst dokumentiert werden.
- **Gerätekennungen sind nicht frei wählbar:** Bezeichner wie `pi4-64bit` und `pi5-64bit` stammen aus einem Beispiel im Imager-Projekt. Die Schema-Beispiele verwenden teils andere Formen wie `pi4`. Welche Kennungen gelten, richtet sich nach den Gerätedefinitionen der verwendeten Imager-Version. Prüfen Sie das für Ihre Version.

Optional ist außerdem `init_format`. Es legt fest, wie Imager Voreinstellungen wie Benutzername oder WLAN ins Image schreibt. Erlaubt sind unter anderem `systemd`, `cloudinit`, `cloudinit-rpi`, `rpi-preseed` und `none`.

---

## Dateien und Kataloge geordnet ablegen

Ein möglicher Ablageplan:

```text
freigaben/
├── vagrant/
│   ├── steuerungs-test-1.0.0.box
│   └── steuerungs-test-1.1.0.box
├── pi-images/
│   ├── pi-werkstatt-1.0.0.img.xz
│   └── pi-werkstatt-1.1.0.img.xz
└── kataloge/
    ├── steuerungs-test.json
    └── pi-images.json
```

Die Namen sind frei gewählt. Entscheidend ist die Aufgabenteilung. Versionierte Dateien werden einmal abgelegt und danach nicht mehr verändert. Kataloge dagegen wachsen, denn jede neue Freigabe kommt als Eintrag hinzu.

### Feste oder neueste Version?

Wer Fehler sucht oder Tests wiederholen will, braucht eine **feste Version**. Nur dann ist klar, dass alle mit demselben Stand arbeiten.

Für den Alltag ist die **neueste freigegebene Version** bequemer. Vagrant wählt sie beim Beziehen der Box automatisch, wenn im Vagrantfile keine `box_version` steht. Eine spätere Update-Prüfung meldet nur, dass eine neuere Box verfügbar ist; die laufende VM wird dadurch nicht geändert.

Beides lässt sich kombinieren: Alle Versionen bleiben abrufbar, und der Katalog führt nur Versionen, die tatsächlich freigegeben sind.

---

## Wo S3 ins Spiel kommt

**S3** (Simple Storage Service) ist ein Dateispeicher von Amazon Web Services, den Programme über das Internet ansprechen. Viele andere Anbieter und selbst betriebene Lösungen wie MinIO bieten eine kompatible Schnittstelle an. Dort lassen sich Box-Dateien, Images und Kataloge ablegen.

Der Ablauf beim Abrufen:

```text
Programm lädt den JSON-Katalog
        ↓
Katalog nennt die Adresse der passenden Datei
        ↓
Programm lädt die Datei herunter
        ↓
Programm vergleicht die Prüfsumme
```

S3 ist dabei nur das Lager. Es versteht weder Vagrant-Kataloge noch Imager-Repositorys und prüft auch nichts.

Typische Stolperstellen:

- **Zugriff.** Katalog und Dateien müssen für die vorgesehenen Personen erreichbar sein. Sind sie privat, braucht es eine Anmeldung, die das jeweilige Programm auch beherrscht.
- **Zeitlich begrenzte Links.** S3 kann Adressen erzeugen, die nach einer festgelegten Zeit ungültig werden. Steht eine solche Adresse im Katalog, schlägt der Download irgendwann fehl.
- **Inkonsistenz.** Name, Version, Adresse und Prüfsumme müssen zusammenpassen. Wer eine Datei neu hochlädt und vergisst, die Prüfsumme anzupassen, bemerkt den Fehler erst beim Download.
- **Überschreiben.** S3 überschreibt Dateien mit gleichem Namen ohne Rückfrage. Die Objekt-Versionierung von S3 kann alte Stände aufbewahren. Sie ersetzt aber keine saubere Benennung.

---

## Ein Freigabeablauf in acht Schritten

**Ziel:** eine neue Vorlage so verteilen, dass jeder Schritt nachvollziehbar ist und die alte Version erhalten bleibt.

1. **Vorlage bauen und testen.** Box oder Image einrichten und auf mindestens einem Gerät ausprobieren.
2. **Versionsnummer festlegen**, zum Beispiel `1.1.0`.
3. **Datei unter versioniertem Namen speichern**, etwa `pi-werkstatt-1.1.0.img.xz`.
4. **Prüfsumme berechnen.** Unter Linux mit `sha256sum`, unter macOS mit `shasum -a 256`, unter Windows in der PowerShell mit `Get-FileHash`. Bei Imager zusätzlich die Prüfsumme und Größe des *entpackten* Images ermitteln.
5. **Datei hochladen** und prüfen, ob sie unter der geplanten Adresse erreichbar ist.
6. **Katalog ergänzen.** Die neue Version mit Adresse und Prüfsumme eintragen.
7. **Katalog prüfen.** Ein JSON-Validator findet Syntaxfehler. Fehlende Pflichtfelder erkennt er nur, wenn ein passendes Schema hinterlegt ist. Für Imager stellt das Projekt ein JSON-Schema bereit.
8. **Mit einem Testgerät über den Katalog installieren.** Erst wenn das klappt, gilt die Version als freigegeben.

**Kontrolle:** Bei Vagrant zeigt `vagrant box list` die lokal installierten Box-Versionen, aber nicht, welche davon eine bestimmte VM verwendet. Prüfen Sie dafür die Metadaten des Vagrant-Projekts. Beim Raspberry-Pi-Image genügt der Repository-Eintrag nicht als Nachweis der installierten Version: Dokumentieren Sie die Version zusätzlich im Image, etwa in einer Versionsdatei, und prüfen Sie sie nach dem Start.

**Häufige Fehler:** ein Komma nach dem letzten Listeneintrag, eine veraltete Prüfsumme nach erneutem Hochladen, ein abgelaufener Link im Katalog, beim Imager eine fehlende Pflichtangabe wie `icon`.

**Version zurücknehmen:** Den neuen Eintrag aus dem Katalog entfernen oder die Vorgängerversion wieder als neueste freigegebene Version führen. Das steuert nur künftige Bezüge; bereits laufende VMs und beschriebene Speichermedien werden dadurch nicht zurückgesetzt. Dafür müssen sie separat auf die gewünschte Version zurückgeführt werden.

---

## Was JSON leistet – und was nicht

JSON sorgt dafür, dass Programme Beschreibungen zuverlässig lesen können. Mehr nicht.

Es baut keine Box und kein Image. Es weiß nicht, ob ein Image auf einem Pi 5 wirklich startet, sondern gibt nur weiter, was jemand eingetragen hat. Zugriffsrechte regelt es ebenso wenig, und eine Datei wird durch JSON nicht vertrauenswürdig.

Dafür braucht es Tests, Zugriffskontrollen und Prüfsummen.

---

## Ausblick: YAML

YAML ist ein weiteres Textformat für strukturierte Daten. Es braucht keine Klammern und meist keine Anführungszeichen. Die Gliederung entsteht durch Einrückung:

```yaml
name: pi-werkstatt
version: "1.0.0"
beschreibung: Grundinstallation für die Werkstatt
```

Das liest sich angenehmer. YAML hat aber eigene Fallstricke: Eine falsche Einrückung ändert die Bedeutung, und manche Werte werden unerwartet umgedeutet. Deshalb steht die Versionsnummer oben in Anführungszeichen. Ohne sie könnte ein Programm zum Beispiel `1.10` als Zahl `1.1` lesen.

Vagrant und der Raspberry Pi Imager dokumentieren für ihre Kataloge beziehungsweise Repositorys ausschließlich JSON. YAML kann trotzdem sinnvoll sein, nämlich als gut lesbare Quelle, aus der ein kleines Skript die benötigte JSON-Datei erzeugt.

Ein möglicher Lernweg:

1. JSON-Grundlagen üben: Schlüssel, Werte, Listen, Klammern.
2. Mit echten Versionsdaten arbeiten.
3. Dateien vor jeder Freigabe validieren.
4. YAML danebenlegen und vergleichen.
5. Erst umwandeln, wenn ein Werkzeug dafür bereitsteht.

---

## Das Wichtigste in Kürze

- Vagrant-Boxen sind Vorlagen für virtuelle Maschinen, Pi-Images Vorlagen für ganze Raspberry-Pi-Systeme.
- JSON beschreibt, welche Versionen es gibt und wo sie liegen. Der Aufbau unterscheidet sich je nach Programm.
- Bei Vagrant gibt es zwei JSON-Dateien: eine in der Box und eine als Versionskatalog.
- Imager-Repositorys haben kein Versionsfeld, aber zwei Prüfsummen und feste Gerätekennungen.
- S3 speichert Dateien und Kataloge, ersetzt aber weder Programme noch Prüfungen.
- Freigegebene Dateien werden nie überschrieben. So lässt sich jede Version wiederherstellen.

---

### Hinweis: HCP Vagrant wird eingestellt

HashiCorp stellt HCP Vagrant ein, seinen Dienst zum Hosten von Boxen. Laut offizieller Dokumentation gilt dieser Zeitplan:

| Datum | Ereignis |
| --- | --- |
| 1. Oktober 2026 | Keine neuen Boxen oder Registrys mehr möglich |
| 2. November 2026 | Ende von Support und Wartung |
| 31. Dezember 2026 | Ende des Betriebs, bestehende Inhalte werden stillgelegt |

Stand heute (26. November 2026) sind die ersten beiden Termine bereits verstrichen. Wer Boxen dort bezieht, sollte sie vor Jahresende auf einen eigenen Speicher mit eigenem Katalog umziehen und die Vagrantfiles anpassen.

---

## Häufige Fragen

**Kann man eine veröffentlichte Datei durch eine neue mit gleichem Namen ersetzen?**
Nein. So würden verschiedene Inhalte unter derselben Versionsnummer verteilt. Eine Prüfsumme macht den Austausch zwar sichtbar, verhindert ihn aber nicht. Siehe „Warum Versionsnummern nötig sind“.

**Wie kehrt man zu einer alten Version zurück?**
Den neuen Eintrag aus dem Katalog entfernen oder die Vorgängerversion wieder als neueste freigegebene Version führen. Das wirkt nur auf künftige Bezüge; laufende VMs und beschriebene Speichermedien müssen separat zurückgesetzt werden.

**Wie prüfe ich eine JSON-Datei?**
`python3 -m json.tool datei.json` prüft die Syntax. Pflichtfelder und programmspezifische Regeln prüft der Befehl nicht; dafür braucht es ein passendes Schema oder einen Test mit dem Zielprogramm.

**Was ist bei Vagrant der Unterschied zwischen `metadata.json` und dem Katalog?**
`metadata.json` liegt im Box-Archiv und beschreibt diese Box, mindestens mit dem Provider. Der externe Katalog listet Versionen und Download-Adressen auf.

**Soll ich eine feste Version oder die neueste freigegebene Version verwenden?**
Für reproduzierbare Tests eine feste Version im Vagrantfile eintragen. Ohne `box_version` bezieht Vagrant die neueste verfügbare Version. `vagrant box update` lädt eine neuere Box herunter, ändert aber keine laufende VM; diese muss dafür zerstört und neu erstellt werden.

---

### Quellen (abgerufen am 26.11.2026)

- Vagrant Box-Katalog: <https://developer.hashicorp.com/vagrant/docs/boxes/box_repository>
- Vagrant Box-Format (`metadata.json`): <https://developer.hashicorp.com/vagrant/docs/boxes/format>
- Vagrant Architekturen: <https://developer.hashicorp.com/vagrant/vagrant-cloud/boxes/architecture>
- Vagrant Versionierung: <https://developer.hashicorp.com/vagrant/docs/boxes/versioning>
- Vagrantfile-Einstellungen: <https://developer.hashicorp.com/vagrant/docs/vagrantfile/machine_settings>
- `vagrant box` (Prüfsummen-Typen): <https://developer.hashicorp.com/vagrant/docs/cli/box>
- HCP Vagrant Einstellung: <https://developer.hashicorp.com/hcp/docs/vagrant/hcp-vagrant-eol>
- Raspberry Pi Imager: <https://www.raspberrypi.com/documentation/computers/imager.html>
- Imager-Schema: <https://github.com/raspberrypi/rpi-imager/blob/main/doc/schema-notes.md> und <https://github.com/raspberrypi/rpi-imager/blob/main/doc/json-schema/os-list-schema.json>
- Imager-Releases: <https://github.com/raspberrypi/rpi-imager/releases>
