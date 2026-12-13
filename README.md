<p align="center">
  <img src="screenshots/cover.jpg" width="360" alt="DeLorean's Batocera Pflegecenter">
</p>

<h1 align="center">DeLorean's Batocera Pflegecenter</h1>

<p align="center">
  <b>Deutsch</b> · <a href="README.en.md">English</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <b>Prüfen · Reparieren · NAS einrichten · Spielstände sichern · Aufräumen</b><br>
  Alles in einem Programm, direkt in Batocera, ohne Konsole und ohne Konfigurationsdateien von Hand.<br>
  <i>Deutsch · English · Italiano — Version 1.0 — Created by DeLorean23</i>
</p>

---

## Was ist das Pflegecenter?

Das Pflegecenter ist ein Programm für den **Ports-Bereich von Batocera**. Du startest es wie ein Spiel, bedienst es mit Controller, Tastatur oder Maus, und es kümmert sich um alles, was bei einem Batocera früher oder später Ärger macht:

- Es **prüft** dein Batocera und sagt dir in einfachen Worten, was nicht stimmt und wie du es behebst.
- Es **richtet deinen ROM-Speicher ein**, besonders Netzwerk-Ordner auf dem **NAS**, und trägt alles korrekt in Batocera ein.
- Es **sichert deine Spielstände** und spielt sie bei Bedarf wieder ein, am besten auf einen USB-Stick.
- Es **räumt auf**: Bilder, Videos und Handbücher, die zu keinem Spiel mehr gehören, findest du mit Vorschau und löschst sie sicher.
- Es **macht nichts heimlich**. Vor jeder Änderung gibt es eine Rückfrage, eine Sicherung und eine Rückgängig-Möglichkeit.

<p align="center">
  <img src="screenshots/de/02_hauptmenue.png" width="720" alt="Hauptmenü">
</p>

## Die wichtigsten Vorteile

| | |
|---|---|
| **Einfach** | Keine Konsole, kein Editor, kein SSH. Alles läuft mit Controller, Maus oder Tastatur direkt am Bildschirm. |
| **Verständlich** | Jede Meldung kommt mit einem Lösungsweg in normaler Sprache, nicht mit Fachchinesisch. |
| **Sicher** | Vor jeder Änderung wird gesichert. Gelöschtes landet zuerst im Papierkorb. Alles lässt sich rückgängig machen. |
| **Für dein NAS gemacht** | Die Verbindung zum NAS richtest du in wenigen Schritten ein. Das Tool prüft, ob sie wirklich läuft. |
| **Passt zu deiner Version** | Die BIOS-Prüfung kennt die Anforderungen der Batocera-Versionen 39 bis 44. |
| **Mehrsprachig** | Deutsch, English und Italiano, beim ersten Start wählbar. |

---

## Installation

1. ZIP herunterladen (unter **Releases**) und entpacken.
2. Den **Inhalt des Ordners `ports`** in den Ports-Ordner deines Batocera kopieren: `/userdata/roms/ports`
3. In Batocera: **Spiele-Liste aktualisieren**.
4. Bei den **Ports** erscheint **„DeLorean's Batocera Pflegecenter"**. Starten, Sprache wählen, fertig.

> Das Tool ändert nichts, bevor du es bestätigst. Der **Schnelltest** liest nur und verändert nichts.

<p align="center">
  <img src="screenshots/de/01_sprache.png" width="520" alt="Sprachauswahl">
</p>

### Bedienung

| Taste | Funktion |
|---|---|
| **A** | Bestätigen / Öffnen |
| **B** | Zurück (bricht auch eine Eingabe ab) |
| **X** | Umschalten, Haken setzen, Passwort zeigen |
| **Y** | Bildschirmtastatur ein / aus |
| **Start** | Fertig / Aktion starten |
| **Select** | Alle auswählen |
| **LB / RB** | Seitenweise blättern |

Mit der Tastatur: **F1** = X, **F4** = Y, **Enter** und **Esc**. Die Maus funktioniert überall.

---

## Alles, was es kann

### 1. Schnelltest und Einzelprüfungen

Der **Schnelltest** prüft in kurzer Zeit alles Wichtige: System, Speicher, BIOS, ROM-Ordner, Netzwerk, Dateirechte und Logs. Das Ergebnis ist eine Ampel-Liste. Grün heißt in Ordnung, orange ist ein Hinweis, rot ist ein Problem.

Bei **jeder Zeile** öffnest du mit A die Details, und zu jedem Problem gibt es einen **Lösungsweg Schritt für Schritt**. Auch bei Grün steht „Was jetzt?", falls du noch etwas tun kannst.

Unter **Einzelne Prüfungen** kannst du gezielt eine Gruppe starten: Spiele und Dateien (BIOS, ROM-Ordner, Emulatoren), Netzwerk und NAS (Netzwerk, Netplay, NAS-Verbindung), System und Fehler (System-Info, Platten, Rechte, Logs) sowie Tests für Grafik, Sound und Controller.

<p align="center">
  <img src="screenshots/de/03_schnelltest.png" width="720" alt="Schnelltest mit Ampel-Ergebnis">
</p>

### 2. BIOS prüfen: was fehlt, was liegt falsch

Viele Emulatoren laufen nur mit der richtigen BIOS-Datei, im richtigen Ordner, mit dem richtigen Inhalt. Das Pflegecenter prüft das für **alle Systeme**:

- Welche BIOS-Dateien **fehlen**?
- Welche liegen im **falschen Ordner**?
- Welche sind **vorhanden, aber falsch oder beschädigt**?
- Das Ganze **passend zu deiner Batocera-Version**, denn die Anforderungen ändern sich von Version zu Version.

Zu jedem System siehst du genau, welche Datei in welchen Ordner gehört. Der Lösungsweg erklärt, was zu tun ist. Dazu gibt es einen **QR-Code**: Du scannst ihn mit dem Handy und bekommst eine fertige Suche zum Thema.

> Das Tool lädt **niemals** BIOS-Dateien herunter und verändert sie auch nicht. Es sagt dir nur, was fehlt.

<p align="center">
  <img src="screenshots/de/05_bios_liste.png" width="48%" alt="BIOS-Prüfung">
  <img src="screenshots/de/06_bios_loesung.png" width="48%" alt="Lösungsweg zur BIOS-Datei">
</p>

*(Die Beispiele zeigen ein Batocera ohne BIOS-Dateien. Auf deinem Gerät siehst du, was bei dir fehlt.)*

### 3. ROM-Speicher einrichten, besonders das NAS

Im normalen Batocera-Menü ist es mühsam, einen Netzwerk-Ordner für die ROMs einzurichten. Man muss Konfigurationsdateien von Hand ändern, und ein Tippfehler reicht, damit nichts mehr startet. Das Pflegecenter nimmt dir das ab:

- **Anleitung „Was passt zu mir?"** erklärt interne Platte, USB, SMB und NFS mit Vor- und Nachteilen.
- **Netzwerk: SMB (Windows-Freigabe, NAS)** ist das Formular für dein NAS: Server, Freigabe, Benutzername, Passwort und SMB-Version. Das Passwort bleibt verdeckt.
- **Netzwerk: NFS** für Linux-Server und manche NAS.
- **USB-Stick / externe Platte** mit Auswahl des Laufwerks, auf Wunsch mit Formatieren.
- **Interne Platte** als Rückweg zu den Standard-Einstellungen.
- **Eigener Mount-Befehl** für Fortgeschrittene.

Das Tool **testet die Verbindung wirklich**, bevor es etwas einträgt. Danach schreibt es die Einstellung in Batocera, **mit Sicherung** und einer Rückgängig-Möglichkeit. Wenn dein Batocera schon ein NAS kennt, **füllt das Tool das Formular selbst aus**, auch wenn es mit einem eigenen Mount-Befehl eingerichtet wurde.

Nach der Änderung fragt das Tool, ob Batocera **sauber ganz neu gestartet** werden soll. Es wird immer das komplette System neu gestartet, nie nur die Oberfläche.

<p align="center">
  <img src="screenshots/de/07_rom_speicher.png" width="48%" alt="ROM-Speicher einrichten">
  <img src="screenshots/de/08_nas_formular.png" width="48%" alt="NAS-Formular (Beispieldaten)">
</p>

*(Im Bild stehen nur Beispieldaten.)*

### 4. Netzwerk durchsuchen: NAS und Freigaben finden

Du weißt die Adresse deines NAS nicht? Kein Problem. Das Pflegecenter **durchsucht dein Heimnetz** (nur lesend, nur dein eigenes Netz) und zeigt dir alle Geräte:

- **Router, NAS, Windows-PCs, Handys, TVs, Drucker** werden erkannt und benannt.
- **Geräte mit Freigaben** sind grün markiert.
- Ein Klick zeigt die **Freigaben und ihre Ordner**. Verlangt das Gerät eine Anmeldung, fragt das Tool nach Benutzername und Passwort. Diese werden **nur für die Abfrage benutzt und dabei nicht gespeichert**.
- Mit einem Klick auf eine Freigabe oder einen Ordner **füllt das Tool das NAS-Formular aus**. Du musst nur noch bestätigen und tippst keine IP-Adresse ab.

<p align="center">
  <img src="screenshots/de/09_netzwerk_scan.png" width="720" alt="Netzwerk durchsuchen (Beispielgeräte)">
</p>

### 5. Spielstände sichern und wieder einspielen

Der **Spielstand-Manager** zeigt alle Systeme mit Spielständen und sichert sie in **eine ZIP-Datei**, für alle Systeme oder nur für die, die du willst. Beim Wiederherstellen wählst du das Backup und die Systeme, die zurückkommen sollen.

Du wählst immer selbst, **wohin** gesichert wird: USB-Stick, NAS oder ein anderer Ordner.

<p align="center">
  <img src="screenshots/de/11_spielstaende.png" width="48%" alt="Spielstand-Manager">
  <img src="screenshots/de/12_spielstaende_ziel.png" width="48%" alt="Ziel für das Backup wählen">
</p>

#### Warum Backups auf USB-Stick oder NAS?

Ein Backup auf **derselben Platte** wie dein Batocera hilft nicht, wenn genau diese Platte kaputtgeht oder du Batocera neu aufsetzt. Dann ist das Backup mit weg. Deshalb zeigt das Tool als Ziel zuerst **externe Medien** (USB-Stick) und **dein NAS**. Die Systemplatte steht zwar zur Wahl, ist aber als **„nicht empfohlen"** markiert.

Sicherungen von Batocera-Startdateien legt das Tool **zusätzlich auf der Boot-Partition** ab. Die kannst du am **Windows-PC lesen**, und eine Hilfe-Seite erklärt dir, was du tun kannst, **wenn Batocera nicht mehr startet**.

### 6. Backups verwalten

Unter **Backups verwalten** siehst du alles an einem Ort: Spielstand-Backups, Boot-Sicherungen, Rückgängig-Sicherungen, Berichte und den Papierkorb, jeweils mit Größe, Datum und Ort. Du wählst aus, was gelöscht werden soll. Das Tool fragt vorher nach, denn **endgültig Gelöschtes ist nicht rückgängig zu machen**.

<p align="center">
  <img src="screenshots/de/13_backup_manager.png" width="720" alt="Backups verwalten">
</p>

### 7. Aufräum-Scanner: verwaiste Dateien finden und sicher löschen

Mit der Zeit sammeln sich **Bilder, Videos und Handbücher** an, deren Spiel längst gelöscht ist, dazu **tote Einträge in den gamelist.xml**. Der Aufräum-Scanner findet sie:

- Du wählst, **welche Systeme** gescannt werden. Es wird nichts verändert, solange du nicht bestätigst.
- Der Scan erkennt ROMs auch **in Unterordnern** und mit **Umlauten**, damit nichts fälschlich als „verwaist" gilt. Er ist auch für **sehr große Sammlungen** gemacht.
- Ist dein NAS eingetragen, aber gerade nicht verbunden, **scannt das Tool nicht**, damit nichts versehentlich als verwaist gemeldet wird.

**Du siehst jede Datei vor dem Löschen:** Wenn du eine Datei in der Liste markierst, zeigt ein Fenster rechts die **Vorschau** mit Bild, Standbild eines Videos oder Textanfang, dazu Größe, Ort und den **Grund**, warum die Datei als verwaist gilt.

- **„Alle Bilder"** und **„Alle Videos"** öffnen mit A die Liste über **alle Systeme**. Angehakt wird nur mit X oder über das Kästchen.
- In der Liste eines Systems zeigt ein Haken bei **Videos** nur noch Videos, ein Haken bei **Bildern** nur noch Bilder. Ohne Haken oder mit allen Haken siehst du alles.
- Vor dem Aufräumen zeigt das Tool eine **Zusammenfassung mit Beispielen**. Mit **„Erst ansehen"** prüfst du die angehakten Dateien nochmal.
- Alles geht erst in den **Papierkorb**. Erst danach entscheidest du, ob du ihn leerst.

<p align="center">
  <img src="screenshots/de/14_scanner_uebersicht.png" width="48%" alt="Aufräum-Scanner: Übersicht">
  <img src="screenshots/de/15_scanner_liste_vorschau.png" width="48%" alt="Liste mit Vorschau">
</p>
<p align="center">
  <img src="screenshots/de/16_scanner_filter_video.png" width="48%" alt="Filter: nur Videos">
  <img src="screenshots/de/17_scanner_bestaetigung.png" width="48%" alt="Zusammenfassung vor dem Aufräumen">
</p>

### 8. Logs ansehen

Statt SSH und Konsole: **Alle Logdateien von Batocera** lassen sich im Tool lesen, mit Blättern und **Suche**. Auffällige Dateien stehen oben, Fehler sind rot markiert. **Passwörter sind verdeckt.**

<p align="center">
  <img src="screenshots/de/18_logs_liste.png" width="720" alt="Logdateien">
</p>

### 9. Bericht und Fehler online suchen

- **Bericht erstellen:** Ein Klick speichert alle Ergebnisse als Textdatei, praktisch für Foren und Hilfe-Anfragen. **Passwörter, IP-Adressen und Namen werden dabei geschwärzt.**
- **Fehler online suchen (QR-Code):** Du tippst einen Fehlertext ein und bekommst einen QR-Code. Dein Handy öffnet damit eine fertige Suche. Auch hier werden persönliche Daten vorher entfernt.

### 10. Anpassen (Modifikation)

Unter **Modifikation** änderst du Batocera, jedes Mal mit Sicherung und Rückgängig-Möglichkeit:

- **Boot-Konfiguration**, **Boot-Bild und Boot-Videos**
- **Bildschirmschoner**, **Hintergrundmusik**, **Themes**, **Bezels**
- **Systeme ausblenden oder löschen**
- **Papierkorb** für alles, was das Tool entfernt hat
- **Aufräum-Scanner** (siehe oben)

### 11. Deinstallieren

Das Pflegecenter lässt sich **restlos entfernen**. Vor der Entscheidung steht genau da, was **gelöscht wird** (Programm, Ports-Eintrag mit Cover, Einstellungen, Zwischenspeicher) und was **bleibt** (deine Backups, ROMs, Spielstände, BIOS-Dateien). Auf Wunsch bleiben deine Backups erhalten.

<p align="center">
  <img src="screenshots/de/20_deinstallieren.png" width="720" alt="Deinstallieren">
</p>

---

## Sicherheit

- **Nichts passiert ohne deine Bestätigung.** Der Schnelltest und alle Prüfungen sind rein lesend.
- **Vor jeder Änderung** an Batocera-Dateien wird gesichert, und es gibt eine **Rückgängig-Liste**.
- **Gelöschtes** geht zuerst in den **Papierkorb**.
- **Zugangsdaten** (NAS, WLAN) werden nur gespeichert, wenn du es willst, und in Logs und Berichten **geschwärzt**.
- Das Tool **lädt keine BIOS-Dateien** und verändert deine **ROMs nie**.

## Hinweise

- Entwickelt für **Batocera 39 bis 44**.
- Die italienische Übersetzung ist teilweise maschinell übersetzt. Verbesserungen sind willkommen.
- Fehler oder Wünsche gern als **Issue** melden. Bitte den **Bericht** aus dem Tool anhängen (Passwörter und IP-Adressen sind darin geschwärzt).

---

<p align="center"><b>Created by DeLorean23</b></p>
