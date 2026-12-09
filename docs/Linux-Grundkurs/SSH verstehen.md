# SSH verstehen: Verbindung, Host-Schlüssel und Anmeldung

Wir arbeiten mit einer Vagrant-VM mit Ubuntu 24.04. Dein echter Rechner ist der **Host**, die virtuelle Maschine der **Gast**. Die Befehle sind deshalb jeweils mit ihrem Ausführungsort gekennzeichnet.

Unter Windows verwendest du für diese Anleitung **Git Bash**. Unter Linux oder macOS verwendest du ein Terminal. Die Beispiele setzen eine POSIX-Shell voraus; sie sind nicht für die Windows-Eingabeaufforderung oder PowerShell geschrieben.

## Ziel und Voraussetzungen

Nach dieser Anleitung kannst du erklären, wie SSH eine Verbindung schützt, wie du den Server beim ersten Kontakt überprüfst und wie du für die VM ein eigenes Anmeldeschlüsselpaar einrichtest.

Du brauchst Git, Vagrant und VirtualBox sowie eine gestartete VM aus diesem Repository. Die VM verwendet standardmäßig die Adresse `192.168.33.10`. Falls du sie beim Start mit `VM_IP` geändert hast, setze in den Beispielen stattdessen deine konfigurierte Adresse ein.

## Erst die Begriffe: Host und VM

Vagrant-Befehle wie `vagrant ssh` und `vagrant ssh-config` führst du **auf dem Host** und im Repository-Ordner aus – dort, wo das `Vagrantfile` liegt.

```bash
# Auf dem Host, im Repository-Ordner
vagrant ssh-config
```

Die Ausgabe zeigt, welche Verbindungseinstellungen Vagrant verwendet, zum Beispiel Benutzer, Port und Schlüsseldatei. Der Befehl meldet dich nicht an und ändert die Einstellungen nicht.

Um eine Shell in der VM zu öffnen, führst du ebenfalls auf dem Host aus:

```bash
# Auf dem Host, im Repository-Ordner
vagrant ssh
```

Ab jetzt befindest du dich **in der VM**. Befehle, die im Folgenden ausdrücklich für die VM bestimmt sind, führst du dort aus. Mit `exit` kehrst du zum Host zurück.

> **Merke:** `vagrant ssh-config` ist ein Host-Befehl. Nach `vagrant ssh` bist du in der VM. Wenn du wieder einen Host-Befehl brauchst, gib zuerst `exit` ein oder öffne ein zweites Host-Terminal.

## Warum SSH mehr als Verschlüsselung braucht

Wenn du dich über ein Netzwerk an einem Rechner anmeldest, können deine Daten über Wege laufen, die du nicht kontrollierst. Telnet überträgt Inhalte unverschlüsselt, auch Passwörter. SSH (Secure Shell) schützt die Verbindung durch Verschlüsselung und Integritätsprüfung.

Aber Verschlüsselung allein reicht nicht: Du möchtest nicht bloß verschlüsselt mit irgendeinem Rechner sprechen, sondern mit dem richtigen. Deshalb prüft SSH auch die Identität des Servers. Erst danach folgt die Anmeldung deines Benutzerkontos.

## Was beim Verbindungsaufbau passiert

Vereinfacht läuft der Aufbau so ab:

1. **Aushandlung:** Client und Server wählen gemeinsame kryptografische Verfahren aus.
2. **Schlüsselaustausch:** Beide Seiten berechnen unabhängig voneinander dasselbe gemeinsame Geheimnis. Dieses Geheimnis wird nicht als fertiger Sitzungsschlüssel über das Netzwerk geschickt.
3. **Servernachweis:** Der Server signiert Daten des konkreten Schlüsselaustauschs mit seinem privaten Host-Schlüssel.
4. **Prüfung durch den Client:** Der Client prüft die Signatur und vergleicht den öffentlichen Host-Schlüssel mit einem bekannten Eintrag oder fragt beim ersten Kontakt nach.
5. **Benutzeranmeldung:** Über den nun geschützten Kanal weist du nach, dass du dich als Benutzer anmelden darfst – zum Beispiel mit einem Passwort oder einem persönlichen Schlüssel.

Aus dem gemeinsamen Geheimnis werden Sitzungsschlüssel abgeleitet. Sie schützen die übertragenen Daten. Auch eine SSH-Passwortanmeldung läuft also innerhalb der verschlüsselten Verbindung; das Passwort wird nicht unverschlüsselt über das Netzwerk geschickt.

Die SSH-Spezifikation trennt Transport, Benutzerauthentifizierung und Verbindung. Diese Liste ist eine vereinfachte Lernhilfe, nicht die vollständige Reihenfolge aller Protokollnachrichten. ([RFC 4253](https://www.rfc-editor.org/rfc/rfc4253), [RFC 4252](https://www.rfc-editor.org/rfc/rfc4252))

## Drei kryptografische Aufgaben

SSH handelt Verfahren für unterschiedliche Aufgaben aus:

| Aufgabe | Beispiel | Zweck |
|---|---|---|
| Gemeinsames Geheimnis berechnen | `curve25519-sha256` | Schlüsselaustausch |
| Serveridentität nachweisen | Ed25519 oder RSA-Host-Schlüssel | Signatur des Schlüsselaustauschs |
| Daten schützen | ChaCha20-Poly1305 oder AES-GCM | Verschlüsselung und Integrität |

`curve25519-sha256` ist ein Schlüsselaustauschverfahren, das Curve25519 verwendet. Ed25519 und RSA bezeichnen dagegen Schlüsseltypen beziehungsweise Verfahren für Signaturen. Die tatsächlich verwendeten Algorithmen hängen davon ab, was Client und Server unterstützen und aushandeln. ([RFC 8731](https://www.rfc-editor.org/rfc/rfc8731))

Bei **symmetrischer Verschlüsselung** verwenden beide Seiten denselben Sitzungsschlüssel. Bei **asymmetrischer Kryptografie** gibt es ein zusammengehöriges Paar aus privatem und öffentlichem Schlüssel.

Wichtig ist die Unterscheidung zwischen zwei Arten von Schlüsselpaaren:

- Der **Host-Schlüssel** gehört zum Server. Der Client prüft damit die Identität des Servers.
- Dein **Benutzerschlüssel** gehört zu deinem Benutzerkonto. Der Server prüft damit deine Anmeldung.

## Den Server beim ersten Kontakt prüfen

Beim direkten Zugriff auf die VM stellst du vom Host aus eine gewöhnliche SSH-Verbindung her:

```bash
# Auf dem Host, in Git Bash oder im Linux-/macOS-Terminal
ssh vagrant@192.168.33.10
```

Beim ersten Kontakt kennt dein SSH-Client den Host-Schlüssel noch nicht. Er zeigt deshalb eine Abfrage mit dem Fingerabdruck, zum Beispiel:

```text
The authenticity of host '192.168.33.10' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Ein **Fingerabdruck** ist ein kurzer Prüfwert des öffentlichen Host-Schlüssels. Wenn du ohne Prüfung `yes` eingibst, akzeptierst du den Schlüssel des ersten Gegenübers. Das heißt *Trust on First Use* (TOFU): Der Schlüssel wird gespeichert und bei späteren Verbindungen verglichen. TOFU erkennt Änderungen, kann aber einen Angreifer beim allerersten Kontakt nicht von selbst ausschließen.

### Fingerabdruck dieser lokalen VM vergleichen

Du kannst die erwarteten Fingerabdrücke über die **VM-Konsole** ermitteln, also im Ubuntu-Fenster von VirtualBox. Melde dich dort als Benutzer `vagrant` an (Passwort: `vagrant`) und öffne ein Terminal. Führe in der VM aus:

```bash
# In der VM, zum Beispiel im Terminal des Ubuntu-Desktops
for key in /etc/ssh/ssh_host_*_key.pub; do
  [ -f "$key" ] && ssh-keygen -lf "$key"
done
```

Lass die SSH-Abfrage auf dem Host zunächst offen. Vergleiche den Fingerabdruck und den Schlüsseltyp aus der Abfrage mit dem passenden Eintrag aus der VM-Konsole. Client und Server handeln aus, welchen gemeinsam unterstützten Host-Schlüsselalgorithmus sie verwenden. Stimmen Typ oder Fingerabdruck nicht überein, brich ab und kläre die Ursache. Stimmen beide überein, kannst du die Verbindung auf dem Host bestätigen.

Das ist eine lokale Laborkontrolle: Sie setzt voraus, dass dein Host, VirtualBox und die VM nicht kompromittiert sind. Für einen fremden Server brauchst du den erwarteten Fingerabdruck aus einer unabhängigen, vertrauenswürdigen Quelle. Eine Abfrage über dieselbe ungeprüfte Netzwerkverbindung wäre keine unabhängige Bestätigung.

### Unbekannter oder geänderter Schlüssel?

- **Beim ersten Kontakt unbekannt:** Vergleiche den Fingerabdruck, bevor du den Schlüssel akzeptierst.
- **Bekannter Schlüssel hat sich geändert:** Eine Meldung wie `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` ist ein Warnsignal. Sie kann auf einen Angriff hindeuten – oder darauf, dass du die VM gelöscht und neu erstellt hast. Eine neue VM kann andere Host-Schlüssel haben, obwohl sie dieselbe IP-Adresse verwendet.

Prüfe erst, ob die Änderung plausibel ist. Wenn du sicher weißt, dass die VM neu erstellt wurde, kannst du auf dem Host den alten Eintrag für diese Adresse entfernen:

```bash
# Auf dem Host; bei geänderter VM_IP die tatsächliche Adresse einsetzen
ssh-keygen -R 192.168.33.10
```

Verbinde dich danach erneut und prüfe den neuen Fingerabdruck. Nicht andersherum.

## Eigenen Schlüssel für die Anmeldung einrichten

Für die Anmeldung mit einem persönlichen SSH-Schlüssel bleibt der private Schlüssel auf dem Host. Auf die VM kommt nur der öffentliche Schlüssel.

### 1. Eigenen Schlüssel auf dem Host erzeugen

Verwende für diese Übung einen eigenen Dateinamen. So überschreibst du nicht versehentlich einen bereits verwendeten Schlüssel.

```bash
# Auf dem Host
ssh-keygen -t ed25519 -C "kurs-vm" -f ~/.ssh/id_ed25519_kurs-vm
```

Vergib eine Passphrase. Sie schützt die private Schlüsseldatei zusätzlich, falls jemand Zugriff auf die Datei erhält. `ssh-keygen` erzeugt zwei Dateien:

- `~/.ssh/id_ed25519_kurs-vm` – privater Schlüssel; nicht weitergeben.
- `~/.ssh/id_ed25519_kurs-vm.pub` – öffentlicher Schlüssel; diesen darfst du auf den Server kopieren.

### 2. Öffentlichen Schlüssel auf die VM kopieren

Wenn `ssh-copy-id` auf deinem Host verfügbar ist, kannst du es verwenden:

```bash
# Auf dem Host; die Host-Schlüsselprüfung muss vorher erfolgt sein
ssh-copy-id -i ~/.ssh/id_ed25519_kurs-vm.pub vagrant@192.168.33.10
```

Unter Windows ist `ssh-copy-id` in Git Bash nicht unbedingt enthalten. Dann kannst du den öffentlichen Schlüssel aus Git Bash über SSH übertragen:

```bash
# Auf dem Host; der Befehl fragt gegebenenfalls nach dem VM-Passwort
cat ~/.ssh/id_ed25519_kurs-vm.pub | ssh vagrant@192.168.33.10 'umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys'
```

Für diese Kurs-VM nennt die [README](../../README.md) das Passwort `vagrant` für den Benutzer `vagrant`. Verwende dieses Passwort ausschließlich in dieser Übungsumgebung, nicht auf einem echten Server. Der Befehl überträgt nur die `.pub`-Datei. Der private Schlüssel bleibt auf deinem Host. Führe den Befehl nicht mehrfach aus, sonst kann derselbe öffentliche Schlüssel mehrfach in `authorized_keys` landen.

### 3. Anmeldung mit dem neuen Schlüssel testen

```bash
# Auf dem Host
ssh -i ~/.ssh/id_ed25519_kurs-vm -o IdentitiesOnly=yes vagrant@192.168.33.10
```

Wenn die Einrichtung funktioniert, meldest du dich mit dem Schlüssel an. SSH kann nach der Passphrase für die private Schlüsseldatei fragen; das ist nicht das Passwort des VM-Benutzers. Wenn ein SSH-Agent den Schlüssel bereits entsperrt hat, erscheint die Abfrage möglicherweise nicht.

## Prüfen und Fehler beheben

Mit `-v` zeigt der SSH-Client zusätzliche Hinweise zum Verbindungsaufbau:

```bash
# Auf dem Host
ssh -v -i ~/.ssh/id_ed25519_kurs-vm vagrant@192.168.33.10
```

Die genaue Ausgabe hängt von OpenSSH und der Konfiguration ab. Achte auf Hinweise zur Host-Schlüsselprüfung und Benutzerauthentifizierung.

Gespeicherte Host-Schlüssel liegen normalerweise auf dem Host in `~/.ssh/known_hosts`. Einträge können gehasht sein und dann nicht direkt als Adresse lesbar erscheinen:

```bash
# Auf dem Host
cat ~/.ssh/known_hosts
```

In der VM kannst du prüfen, ob der öffentliche Schlüssel eingetragen ist:

```bash
# In der VM
cat ~/.ssh/authorized_keys
```

Häufige Ursachen für eine abgewiesene Schlüsselanmeldung:

- **Falsche Datei kopiert:** Auf die VM gehört der Inhalt der `.pub`-Datei. Den privaten Schlüssel lässt du auf dem Host.
- **Zu offene Dateirechte:** Übliche Rechte sind `700` für `~/.ssh` und `600` für `authorized_keys`. Der Kopierbefehl oben setzt diese Rechte bereits.
- **Falscher Schlüssel beim Verbinden:** Verwende `-i ~/.ssh/id_ed25519_kurs-vm`, wie im Testbefehl gezeigt.
- **Host-Schlüsselwarnung ignoriert oder ungeklärt:** Nicht wegklicken. Erst die Ursache prüfen.
- **Vagrant-Befehl im falschen Ordner:** `vagrant ssh` und `vagrant ssh-config` benötigen auf dem Host den Repository-Ordner mit dem `Vagrantfile`.

## Aufräumen

Um die Schlüsselanmeldung rückgängig zu machen, entferne in der VM die passende Zeile aus `~/.ssh/authorized_keys`. Entferne nicht versehentlich andere Schlüssel, die du noch verwendest.

Den gespeicherten Host-Schlüssel für die VM-Adresse kannst du auf dem Host gezielt entfernen:

```bash
# Auf dem Host
ssh-keygen -R 192.168.33.10
```

Wenn du das Übungsschlüsselpaar löschen möchtest, prüfe zuerst, dass es nicht für andere Verbindungen verwendet wird. Dieser Befehl löscht beide Dateien unwiederbringlich:

```bash
# Auf dem Host
rm ~/.ssh/id_ed25519_kurs-vm ~/.ssh/id_ed25519_kurs-vm.pub
```

`vagrant destroy` löscht die VM. Der Ordner `workspace/` ist laut [README](../../README.md) mit dem Host geteilt und bleibt dadurch außerhalb der VM erhalten. Prüfe vor dem Löschen trotzdem, ob du weitere Daten nur innerhalb der VM gespeichert hast.

## Fortgeschritten: Passwortanmeldung abschalten

Das Abschalten der SSH-Passwortanmeldung ist für die Schlüsselübung nicht erforderlich. Eine Änderung an der falschen Stelle oder ein nicht getesteter Schlüssel kann dich aussperren. Ubuntu kann zusätzliche Einstellungen aus `/etc/ssh/sshd_config.d/` laden; deshalb muss eine Änderung an `/etc/ssh/sshd_config` nicht die wirksame Einstellung sein.

Wenn du das als Fortgeschrittenenübung ausprobieren möchtest, lass eine bestehende Sitzung offen, prüfe die tatsächlich wirksame Konfiguration und die Syntax und teste die Schlüsselanmeldung in einer zweiten Sitzung, **bevor** du die bestehende Sitzung schließt. `systemctl status ssh` zeigt nur den Dienststatus, nicht ob `PasswordAuthentication no` tatsächlich greift. Für diesen Einstieg ändern wir die Serverkonfiguration daher nicht.

## Kernpunkte

1. Vagrant-Befehle führst du auf dem Host im Repository-Ordner aus; nach `vagrant ssh` befindest du dich in der VM.
2. Der Schlüsselaustausch schützt die Verbindung, aber die Serveridentität muss ebenfalls geprüft werden.
3. Beim ersten Kontakt prüfst du den Host-Fingerabdruck. Bei einer geänderten Identität klärst du erst die Ursache.
4. Der private Benutzerschlüssel bleibt auf deinem Host; auf die VM kommt nur der öffentliche Schlüssel.
5. Auch eine Passwortanmeldung läuft bei SSH über den verschlüsselten Kanal.

## Glossar

- **Asymmetrische Kryptografie:** Verfahren mit zusammengehörigem privatem und öffentlichem Schlüssel.
- **Fingerabdruck:** Kurzer Prüfwert eines öffentlichen Schlüssels.
- **Gast:** Die virtuelle Maschine, die in VirtualBox auf dem Host läuft.
- **Host:** Dein echter Rechner, auf dem VirtualBox und Vagrant laufen.
- **Host-Schlüssel:** Schlüssel des Servers, der zur Prüfung seiner Identität dient.
- **Host-Only-Netzwerk:** Privates Netzwerk zwischen Host und virtueller Maschine.
- **Integritätsprüfung:** Prüfung, ob übertragene Daten unterwegs verändert wurden.
- **Man-in-the-Middle (MitM):** Angriff, bei dem sich ein Angreifer zwischen Kommunikationspartner schaltet.
- **Passphrase:** Geheime Zeichenfolge, die eine private Schlüsseldatei zusätzlich schützt.
- **Schlüsselaustausch:** Verfahren, mit dem zwei Seiten ein gemeinsames Geheimnis berechnen.
- **Sitzungsschlüssel:** Schlüssel, der für den Schutz einer konkreten Verbindung verwendet wird.
- **SSH:** Secure Shell, ein Protokoll für verschlüsselte Fernzugriffe und weitere Netzwerkdienste.
- **TOFU:** *Trust on First Use*; der beim ersten Kontakt akzeptierte Host-Schlüssel wird für spätere Vergleiche gespeichert.
- **VM (virtuelle Maschine):** Simulierter Computer, der als Programm auf dem Host läuft.

## Weiterlesen

- [README des Projekts](../../README.md)
- [Vagrantfile des Projekts](../../Vagrantfile)
- [RFC 4253: SSH Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [RFC 4252: SSH Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [RFC 8731: Curve25519 and Curve448 for SSH](https://www.rfc-editor.org/rfc/rfc8731)
- [OpenBSD-Handbuch zu `ssh-keygen`](https://man.openbsd.org/ssh-keygen)

## Schlagworte

SSH, OpenSSH, Kryptografie, Vagrant, Ubuntu, Linux, Git Bash, VirtualBox, Netzwerk, Sicherheit, Ed25519, Man-in-the-Middle
