### SSH verstehen: Schlüsselaustausch, Man-in-the-Middle und die Kryptografie dahinter

**Ausgangssituation:** Wir gehen von einer einzelnen Vagrant-VM mit Ubuntu 24.04 aus. Der Host ist dein Rechner, der Gast die VM.

---

**Ziel**

Nach dem Lesen kannst du erklären, was beim Aufbau einer SSH-Verbindung passiert, warum SSH vor Man-in-the-Middle-Angriffen schützen kann und wie du einen eigenen Schlüssel für die Anmeldung einrichtest. Auch die Warnung `Host key verification failed` sollte danach weniger geheimnisvoll wirken.

**Voraussetzungen**

Du brauchst den Host-Rechner mit VirtualBox, Vagrant und Git sowie eine laufende VM aus dem Repository. Die README beschreibt Ubuntu 24.04 und den Zugriff mit `vagrant ssh`. Für die folgenden Schritte reichen außerdem `cd`, `ls`, `cat` und ein Editor wie `nano`. ([github.com](https://github.com/kraeml/robotics-lab-vm/blob/main/README.md))

---

**1. Das Problem: Wer sitzt am anderen Ende?**

Wenn du dich über ein Netzwerk an einem Rechner anmeldest, können deine Daten Wege nehmen, die du nicht kontrollierst. Telnet überträgt Inhalte unverschlüsselt – Passwörter eingeschlossen. SSH (Secure Shell, ein Protokoll für sichere Fernzugriffe) schützt die Verbindung durch Verschlüsselung und prüft die Identität des Servers.

Beides gehört zusammen. Verschlüsselung allein hilft wenig, wenn du verschlüsselt mit dem falschen Rechner sprichst. SSH setzt deshalb nicht nur auf Geheimhaltung, sondern auch auf Serverauthentifizierung und Integritätsprüfung. ([rfc-editor.org](https://www.rfc-editor.org/info/rfc4253/))

---

**2. Erst einmal in die VM**

Öffne auf dem Host ein Terminal im Repository-Ordner und starte die Verbindung:

```bash
vagrant ssh
```

Vagrant liest die Verbindungsdaten aus dem `Vagrantfile` und nutzt dafür seine SSH-Konfiguration samt Schlüssel. Mit diesem Befehl kannst du sie anzeigen:

```bash
vagrant ssh-config
```

Dort findest du unter anderem `HostName`, `Port`, `User` und `IdentityFile`. Die genauen Werte hängen von der Vagrant- und VM-Konfiguration ab. `vagrant ssh` funktioniert im Repository-Ordner, weil Vagrant dort das `Vagrantfile` findet. ([github.com](https://github.com/kraeml/robotics-lab-vm/blob/main/README.md))

Das Repository konfiguriert außerdem ein privates Host-Only-Netzwerk (ein Netzwerk zwischen Host und VM) mit der Standardadresse `192.168.33.10`. Diese Adresse kannst du direkt ansprechen:

```bash
ssh vagrant@192.168.33.10
```

Die Adresse lässt sich im `Vagrantfile` über die Umgebungsvariable `VM_IP` ändern. Sie ist also der Standardwert dieses Projekts, keine allgemeine Vagrant-Vorgabe. ([github.com](https://github.com/kraeml/robotics-lab-vm/blob/main/Vagrantfile))

---

**3. Was beim SSH-Verbindungsaufbau passiert**

Grob läuft es so ab:

1. **Aushandlung:** Client und Server vergleichen ihre unterstützten kryptografischen Verfahren und wählen passende aus.
2. **Schlüsselaustausch:** Beide Seiten berechnen ein gemeinsames Geheimnis. Es wird nicht als fertiger Schlüssel über die Leitung geschickt.
3. **Serveridentität:** Der Server weist mit seinem Host-Schlüssel nach, dass er den privaten Schlüssel zu diesem Server besitzt.
4. **Host-Schlüsselprüfung:** Der Client vergleicht den Host-Schlüssel mit einem bekannten Eintrag oder fragt beim ersten Kontakt nach.
5. **Benutzeranmeldung:** Erst danach weist du nach, dass du dich als Benutzer anmelden darfst – etwa mit Passwort oder deinem persönlichen Schlüssel.

Das ist eine vereinfachte Darstellung. Die SSH-Spezifikation beschreibt getrennt die Transport-, Authentifizierungs- und Verbindungsschicht. ([rfc-editor.org](https://www.rfc-editor.org/info/rfc4253/))

**Der Schlüsselaustausch**

Ein verbreitetes Prinzip für den Schlüsselaustausch heißt Diffie-Hellman. In modernen Varianten kommen elliptische Kurven zum Einsatz; Curve25519 ist ein bekanntes Beispiel. Client und Server können so über einen abhörbaren Kanal dasselbe gemeinsame Geheimnis berechnen, ohne es direkt zu übertragen.

Als Bild: Zwei Personen mischen je eine geheime Farbe in eine gemeinsame Grundfarbe, tauschen die Mischungen aus und fügen dann jeweils ihre eigene geheime Farbe hinzu. Beide erhalten am Ende dieselbe Mischung. Wer nur die Zwischenstände sieht, kennt die geheimen Zutaten nicht. Die Analogie hinkt, wie Analogien das eben tun: Bei Kryptografie beruht die Sicherheit auf mathematischen Problemen und Annahmen – nicht darauf, dass niemand die Farbe ordentlich vermessen kann.

Aus dem Schlüsselaustausch werden Sitzungsschlüssel abgeleitet. Damit werden die Daten dieser Verbindung geschützt. Die konkreten Algorithmen hängen davon ab, was Client und Server unterstützen und gemeinsam auswählen. ([rfc-editor.org](https://www.rfc-editor.org/info/rfc4253/))

---

**4. Drei kryptografische Aufgaben**

SSH verwendet mehrere Verfahren, die verschiedene Aufgaben erfüllen:

| Aufgabe | Beispiel | Was es tut |
|---|---|---|
| Gemeinsames Geheimnis berechnen | Curve25519 | Ermöglicht den Schlüsselaustausch |
| Identität nachweisen | Ed25519, RSA | Dient unter anderem zur Signatur des Schlüsselaustauschs |
| Daten schützen | ChaCha20-Poly1305, AES-GCM | Verschlüsselt Daten und schützt ihre Integrität |

**Symmetrische Verschlüsselung** bedeutet, dass beide Seiten denselben Sitzungsschlüssel verwenden. Sie eignet sich gut für den laufenden Datenstrom. Bei **asymmetrischer Kryptografie** gibt es ein zusammengehöriges Paar aus privatem und öffentlichem Schlüssel. Der private Schlüssel bleibt geheim; der öffentliche Schlüssel hilft dabei, Signaturen zu prüfen oder eine Anmeldung zu verifizieren.

Eine wichtige Unterscheidung: Der **Host-Schlüssel** gehört zur Identität des Servers. Dein **Benutzerschlüssel** dient dagegen dazu, dich am Server anzumelden. Beides sind Schlüsselpaare, aber sie beantworten unterschiedliche Fragen: „Ist das der richtige Server?“ und „Darf sich dieser Benutzer anmelden?“ Die SSH-Spezifikationen trennen Transport und Benutzeranmeldung entsprechend. ([rfc-editor.org](https://www.rfc-editor.org/info/rfc4253/))

---

**5. Man-in-the-Middle: Der Haken beim ersten Kontakt**

Bei einem Man-in-the-Middle-Angriff (MitM, ein Angreifer schaltet sich zwischen zwei Kommunikationspartner) kann ein Angreifer versuchen, getrennte Verbindungen zu dir und zum Server aufzubauen. Der Schlüsselaustausch allein verhindert das nicht. Entscheidend ist, dass du die Identität des Servers prüfst.

Beim ersten Kontakt kennt dein SSH-Client den Host-Schlüssel noch nicht. Darum zeigt er eine Abfrage in dieser Art:

```text
The authenticity of host '192.168.33.10' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Der angezeigte Fingerabdruck ist eine kurze Prüfsumme des Host-Schlüssels. Wenn du ungeprüft `yes` eingibst, akzeptierst du den Schlüssel des ersten Gegenübers. Dieses Verfahren heißt *Trust on First Use* (TOFU): Beim ersten Kontakt wird der Schlüssel gespeichert, bei späteren Kontakten wird er damit verglichen.

In einem Kurs mit lokaler VM kannst du den Fingerabdruck zusätzlich in der VM auslesen. Melde dich mit `vagrant ssh` an und führe dort aus:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Vergleiche den ausgegebenen Fingerabdruck mit der Abfrage auf dem Host. Stimmen sie überein, kannst du den Schlüssel akzeptieren. Diese Prüfung hilft nur, wenn du der VM-Verbindung und ihrem Terminal vertraust. In einem echten Netzwerk solltest du den Fingerabdruck über einen unabhängigen, vertrauenswürdigen Kanal erhalten.

**Wenn sich der Host-Schlüssel ändert**

Eine Meldung wie `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` solltest du nicht einfach wegklicken. Sie kann auf einen Angriff hindeuten – oder darauf, dass du die VM mit `vagrant destroy` gelöscht und neu erstellt hast. Eine neu erstellte VM kann andere Host-Schlüssel haben, obwohl sie dieselbe IP-Adresse verwendet.

Prüfe zuerst, ob die Änderung plausibel ist. Wenn du sicher weißt, dass die VM neu erstellt wurde, kannst du den alten Eintrag für diese Adresse entfernen:

```bash
ssh-keygen -R 192.168.33.10
```

Danach verbindest du dich erneut und prüfst den neuen Fingerabdruck. Nicht andersherum.

---

**6. Anmeldung mit eigenem Schlüsselpaar**

Du kannst dich statt mit einem Passwort mit einem persönlichen SSH-Schlüsselpaar anmelden. Das private Stück bleibt auf deinem Host; auf die VM kommt nur der öffentliche Schlüssel.

**Schritt 1: Schlüssel auf dem Host erzeugen**

```bash
ssh-keygen -t ed25519 -C "kurs-vm"
```

Bestätige den vorgeschlagenen Speicherort oder gib einen eigenen an. Vergib eine Passphrase, um die private Schlüsseldatei zusätzlich zu schützen. `ssh-keygen` speichert den privaten Schlüssel und legt daneben eine Datei mit der Endung `.pub` für den öffentlichen Schlüssel an. ([man.openbsd.org](https://man.openbsd.org/ssh-keygen))

- `id_ed25519`: privater Schlüssel – nicht weitergeben.
- `id_ed25519.pub`: öffentlicher Schlüssel – dieser darf auf den Server kopiert werden.

**Schritt 2: Öffentlichen Schlüssel kopieren**

Wenn `ssh-copy-id` auf deinem Host vorhanden ist:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub vagrant@192.168.33.10
```

Das Repository nennt für den Benutzer `vagrant` das Passwort `vagrant`. Das gehört ausschließlich in diese Übungsumgebung, nicht auf einen echten Server. ([github.com](https://github.com/kraeml/robotics-lab-vm/blob/main/README.md))

Unter Windows kann `ssh-copy-id` fehlen. Dann musst du den Inhalt der `.pub`-Datei in der VM in `~/.ssh/authorized_keys` eintragen. Achte darauf, die gesamte Schlüsselzeile zu kopieren – nicht die private Datei.

**Schritt 3: Verbindung testen**

```bash
ssh vagrant@192.168.33.10
```

Bei erfolgreicher Einrichtung fragt SSH nach der Passphrase des privaten Schlüssels, nicht nach dem VM-Passwort. Der private Schlüssel wird dabei nicht an den Server gesendet: Der Client weist nach, dass er ihn verwenden kann.

---

**7. Prüfen, was passiert ist**

Mit `-v` erhältst du mehr Details zum Verbindungsaufbau:

```bash
ssh -v vagrant@192.168.33.10
```

Die genaue Ausgabe hängt von der OpenSSH-Version und der Konfiguration ab. Suche nach Zeilen zur Host-Schlüsselprüfung und zur Benutzerauthentifizierung. Der folgende Befehl zeigt gespeicherte Host-Schlüssel; Einträge können gehasht sein und dann nicht direkt als Adresse lesbar erscheinen:

```bash
cat ~/.ssh/known_hosts
```

In der VM kannst du prüfen, ob dein öffentlicher Schlüssel eingetragen ist:

```bash
cat ~/.ssh/authorized_keys
```

---

**8. Häufige Fehler**

- **Falsche Dateirechte:** Der SSH-Server kann einen Schlüssel ignorieren, wenn Verzeichnis- oder Dateirechte zu offen sind. Übliche Werte sind `700` für `~/.ssh` und `600` für `authorized_keys`:

  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/authorized_keys
  ```

- **Falsche Datei kopiert:** Auf den Server gehört der Inhalt der `.pub`-Datei. Den privaten Schlüssel lässt du auf dem Host.
- **Keine Passphrase gesetzt:** Das funktioniert, aber eine gestohlene private Schlüsseldatei ist dann nicht durch eine zusätzliche Passphrase geschützt.
- **Host-Schlüsselwarnung ignoriert:** Erst Ursache klären, dann gegebenenfalls den alten Eintrag entfernen.
- **Befehl im falschen Ordner ausgeführt:** `vagrant ssh` braucht den Repository-Ordner mit dem `Vagrantfile`. ([github.com](https://github.com/kraeml/robotics-lab-vm/blob/main/README.md))

---

**9. Aufräumen**

Um die Anmeldung mit dem eigenen Schlüssel rückgängig zu machen, entfernst du die betreffende Zeile aus `~/.ssh/authorized_keys` in der VM. Um den gespeicherten Host-Schlüssel für die VM-Adresse zu entfernen, verwendest du `ssh-keygen -R 192.168.33.10`.

Wenn du dein Schlüsselpaar löschen willst, prüfe erst, ob es noch für andere Verbindungen verwendet wird. Der folgende Befehl entfernt beide Dateien unwiederbringlich:

```bash
rm ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

`vagrant destroy` löscht die VM. Das Repository beschreibt den Ordner `workspace/` als geteilten Ordner auf dem Host; diese Daten bleiben daher außerhalb der VM erhalten. Prüfe vor dem Löschen trotzdem, ob du weitere Daten nur innerhalb der VM gespeichert hast. ([github.com](https://github.com/kraeml/robotics-lab-vm/blob/main/README.md))

---

**10. Fortgeschritten: Passwortanmeldung abschalten**

Für die Kurs-VM kannst du ausprobieren, wie sich eine SSH-Serverkonfiguration ändert. Im Produktivbetrieb solltest du dabei vorsichtiger sein: Wenn du die Schlüsselanmeldung nicht vorher getestet hast, sperrst du dich möglicherweise aus.

In `/etc/ssh/sshd_config` lässt sich `PasswordAuthentication no` setzen. Ubuntu kann zusätzlich Konfigurationsdateien unter `/etc/ssh/sshd_config.d/` verwenden; eine einzelne Änderung an der Hauptdatei muss also nicht die wirksame Einstellung sein. Prüfe die tatsächlich geladene Konfiguration, bevor du den Dienst neu startest. Unter Ubuntu heißt der Dienst üblicherweise `ssh`; kontrolliere den Status mit:

```bash
systemctl status ssh
```

Du kannst den Verbindungsaufbau auch mit Wireshark im eigenen Lab beobachten. Sichtbar sind zunächst unter anderem Versionsinformationen und Teile der Aushandlung; nach Aktivierung der Verschlüsselung sind Nutzdaten nicht einfach im Klartext lesbar. Ein Paketmitschnitt ersetzt allerdings keine sichere Fingerabdruckprüfung.

---

**Kernpunkte**

1. Der Schlüsselaustausch erzeugt ein gemeinsames Geheimnis, verhindert für sich allein aber keinen MitM-Angriff.
2. Der Host-Schlüssel hilft, den Server zu identifizieren – du musst den Fingerabdruck beim ersten Kontakt sinnvoll prüfen.
3. Dein persönlicher Schlüssel dient der Anmeldung. Der private Teil bleibt auf deinem Rechner.
4. Ändert sich ein bekannter Host-Schlüssel, prüfe zuerst den Grund. Erst danach kommt `ssh-keygen -R`.

**Weiterlesen**

- [Repository `robotics-lab-vm`](https://github.com/kraeml/robotics-lab-vm)
- [README des Repositories](https://github.com/kraeml/robotics-lab-vm/blob/main/README.md)
- [RFC 4253: SSH Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [RFC 4252: SSH Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [OpenBSD-Handbuch zu `ssh-keygen`](https://man.openbsd.org/ssh-keygen)

Die Links wurden beim Abruf geprüft. Die RFC-Seiten erläutern das Protokoll; das Repository belegt die hier genannten Angaben zur Kurs-VM. ([github.com](https://github.com/kraeml/robotics-lab-vm))

**Glossar**

- **Asymmetrische Kryptografie:** Verfahren mit zusammengehörigem privatem und öffentlichem Schlüssel.
- **Diffie-Hellman:** Verfahren, mit dem zwei Seiten ein gemeinsames Geheimnis berechnen, ohne es direkt zu übertragen.
- **Fingerabdruck:** Kurze Prüfsumme eines Schlüssels, die den Vergleich erleichtert.
- **Host-Schlüssel:** Schlüssel des Servers, mit dem dieser seine Identität gegenüber dem Client nachweist.
- **Host-Only-Netzwerk:** Privates Netzwerk zwischen Host-Rechner und virtueller Maschine.
- **Man-in-the-Middle (MitM):** Angriff, bei dem sich ein Angreifer zwischen Kommunikationspartner schaltet.
- **Passphrase:** Geheime Zeichenfolge, die eine private Schlüsseldatei zusätzlich schützt.
- **Sitzungsschlüssel:** Schlüssel, der für die Verschlüsselung einer konkreten Verbindung verwendet wird.
- **SSH:** Secure Shell, ein Protokoll für verschlüsselte Fernzugriffe und weitere Netzwerkdienste.
- **Symmetrische Verschlüsselung:** Verschlüsselung, bei der beide Seiten denselben Schlüssel verwenden.
- **TOFU:** *Trust on First Use*; der beim ersten Kontakt akzeptierte Host-Schlüssel wird für spätere Vergleiche gespeichert.

**Schlagworte**

`SSH` `OpenSSH` `Kryptografie` `Vagrant` `Ubuntu` `Linux` `VirtualBox` `Netzwerk` `Sicherheit` `Ed25519` `Man-in-the-Middle`

---

### Einschätzung

- **Fachliche Korrektheit:** Die Erklärung von SSH, Host-Schlüsseln, Benutzeranmeldung und `ssh-keygen` wurde mit den SSH-RFCs und OpenBSD-Handbuchseiten abgeglichen. Die Befehle wurden nicht in der konkreten VM getestet; insbesondere der manuelle Weg für `ssh-copy-id` unter Windows bleibt eine allgemeine Anleitung.
- **Aktualität:** Repository und README wurden beim Abruf geprüft. Das Projekt verwendet Ubuntu 24.04 und konfiguriert standardmäßig `192.168.33.10` in einem Host-Only-Netzwerk. OpenSSH-Versionen und ausgehandelte Algorithmen können sich je nach Installation unterscheiden; deshalb steht hier keine konkrete Versionsnummer.
- **Alternativen:** Für diese Übung ist `vagrant ssh` der einfache Zugang. Für den direkten Zugriff auf `192.168.33.10` eignet sich ein eigener Ed25519-Schlüssel. In größeren Installationen kommen zusätzlich SSH-Zertifikate oder zentral verwaltete Zugangslösungen infrage; sie sind für diesen Einstieg nicht nötig.
