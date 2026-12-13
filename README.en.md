<p align="center">
  <img src="screenshots/cover.jpg" width="360" alt="DeLorean's Batocera Pflegecenter">
</p>

<h1 align="center">DeLorean's Batocera Pflegecenter</h1>

<p align="center">
  <a href="README.md">Deutsch</a> · <b>English</b> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <b>Check · Repair · Set up NAS · Back up saves · Clean up</b><br>
  Everything in one program, right inside Batocera. No console and no editing config files by hand.<br>
  <i>Deutsch · English · Italiano — Version 1.0 — Created by DeLorean23</i>
</p>

---

## What is the Pflegecenter?

("Pflegecenter" is German for "care center".) It is a program for the **Ports section of Batocera**. You start it like a game and use it with a controller, keyboard or mouse. It takes care of everything that sooner or later causes trouble on a Batocera:

- It **checks** your Batocera and tells you in plain words what is wrong and how to fix it.
- It **sets up your ROM storage**, especially network folders on your **NAS**, and enters everything correctly in Batocera.
- It **backs up your save games** and restores them when needed, best onto a USB stick.
- It **cleans up**: images, videos and manuals that no longer belong to any game are found with a preview and deleted safely.
- It **never does anything behind your back**. Before every change there is a confirmation, a backup and a way to undo it.

<p align="center">
  <img src="screenshots/en/02_hauptmenue.png" width="720" alt="Main menu">
</p>

## Main benefits

| | |
|---|---|
| **Simple** | No console, no editor, no SSH. Everything works with a controller, mouse or keyboard right on screen. |
| **Understandable** | Every message comes with a solution in plain language, not jargon. |
| **Safe** | A backup is made before every change. Deleted files go to the trash first. Everything can be undone. |
| **Made for your NAS** | You set up the NAS connection in a few steps. The tool checks that it really works. |
| **Fits your version** | The BIOS check knows the requirements of Batocera versions 39 to 44. |
| **Multilingual** | German, English and Italian, selectable at first start. |

---

## Installation

1. Download the ZIP (under **Releases**) and unpack it.
2. Copy the **contents of the `ports` folder** into the Ports folder of your Batocera: `/userdata/roms/ports`
3. In Batocera: **update the games list**.
4. **"DeLorean's Batocera Pflegecenter"** appears under **Ports**. Start it, pick a language, done.

> The tool changes nothing before you confirm. The **Quick test** only reads and changes nothing.

<p align="center">
  <img src="screenshots/en/01_sprache.png" width="520" alt="Language selection">
</p>

### Controls

| Button | Function |
|---|---|
| **A** | Confirm / open |
| **B** | Back (also cancels an input) |
| **X** | Toggle, tick, show password |
| **Y** | On-screen keyboard on / off |
| **Start** | Done / start action |
| **Select** | Select all |
| **LB / RB** | Page up / down |

With a keyboard: **F1** = X, **F4** = Y, **Enter** and **Esc**. The mouse works everywhere.

---

## Everything it can do

### 1. Quick test and single checks

The **Quick test** checks everything important in a short time: system, storage, BIOS, ROM folders, network, file permissions and logs. The result is a traffic-light list: green is fine, orange is a note, red is a problem.

Press A on **any line** for details. Every problem comes with a **step-by-step solution**. Even on green there is a "What now?" if you can still do something.

Under **Single checks** you can start one group on purpose: games and files (BIOS, ROM folders, emulators), network and NAS (network, netplay, NAS connection), system and errors (system info, disks, permissions, logs) and tests for graphics, sound and controllers.

<p align="center">
  <img src="screenshots/en/03_schnelltest.png" width="720" alt="Quick test with traffic-light result">
</p>

### 2. Check the BIOS: what is missing, what is in the wrong place

Many emulators only run with the right BIOS file, in the right folder, with the right content. The Pflegecenter checks this for **all systems**:

- Which BIOS files are **missing**?
- Which are in the **wrong folder**?
- Which are **present but wrong or damaged**?
- All of it **matching your Batocera version**, because the requirements change from version to version.

For each system you see exactly which file belongs in which folder. The solution explains what to do. There is also a **QR code**: scan it with your phone and get a ready-made search on the topic.

> The tool **never** downloads BIOS files and never changes them. It only tells you what is missing.

<p align="center">
  <img src="screenshots/en/05_bios_liste.png" width="48%" alt="BIOS check">
  <img src="screenshots/en/06_bios_loesung.png" width="48%" alt="Solution for a BIOS file">
</p>

*(The examples show a Batocera without BIOS files. On your device you see what is missing there.)*

### 3. Set up ROM storage, especially the NAS

In the normal Batocera menu it is tedious to set up a network folder for your ROMs. You have to change configuration files by hand, and one typo is enough to stop everything from starting. The Pflegecenter takes that off your hands:

- **Guide "What suits me?"** explains internal disk, USB, SMB and NFS with pros and cons.
- **Network: SMB (Windows share, NAS)** is the form for your NAS: server, share, user name, password and SMB version. The password stays hidden.
- **Network: NFS** for Linux servers and some NAS devices.
- **USB stick / external disk** with drive selection, with formatting on request.
- **Internal disk** as the way back to the default settings.
- **Custom mount command** for advanced users.

The tool **really tests the connection** before it enters anything. Then it writes the setting into Batocera, **with a backup** and a way to undo it. If your Batocera already knows a NAS, **the tool fills in the form itself**, even if it was set up with a custom mount command.

After the change the tool asks whether Batocera should be **cleanly restarted as a whole**. The complete system is always restarted, never just the frontend.

<p align="center">
  <img src="screenshots/en/07_rom_speicher.png" width="48%" alt="Set up ROM storage">
  <img src="screenshots/en/08_nas_formular.png" width="48%" alt="NAS form (example data)">
</p>

*(The picture contains example data only.)*

### 4. Search the network: find NAS and shares

You do not know the address of your NAS? No problem. The Pflegecenter **searches your home network** (read-only, only your own network) and shows all devices:

- **Routers, NAS, Windows PCs, phones, TVs and printers** are recognised and named.
- **Devices with shares** are marked green.
- A click shows the **shares and their folders**. If the device asks for a login, the tool asks for user name and password. These are **only used for the query and are not stored**.
- A click on a share or folder **fills in the NAS form for you**. You only confirm, and you never type an IP address.

<p align="center">
  <img src="screenshots/en/09_netzwerk_scan.png" width="720" alt="Search the network (example devices)">
</p>

### 5. Back up and restore save games

The **save manager** shows all systems with save games and backs them up into **one ZIP file**, for all systems or only those you choose. When restoring, you pick the backup and the systems that should come back.

You always choose **where** the backup goes: USB stick, NAS or another folder.

<p align="center">
  <img src="screenshots/en/11_spielstaende.png" width="48%" alt="Save manager">
  <img src="screenshots/en/12_spielstaende_ziel.png" width="48%" alt="Choose the backup destination">
</p>

#### Why back up to a USB stick or NAS?

A backup on the **same disk** as your Batocera does not help if exactly that disk fails or you set Batocera up again. The backup would be gone too. That is why the tool lists **external media** (USB stick) and **your NAS** first. The system disk is available, but marked **"not recommended"**.

Backups of Batocera start-up files are also stored **on the boot partition**. You can **read them on a Windows PC**, and a help page explains what you can do **if Batocera no longer starts**.

### 6. Manage backups

Under **Manage backups** you see everything in one place: save backups, boot backups, undo backups, reports and the trash, each with size, date and location. You choose what to delete. The tool asks first, because **anything deleted for good cannot be undone**.

<p align="center">
  <img src="screenshots/en/13_backup_manager.png" width="720" alt="Manage backups">
</p>

### 7. Clean-up scanner: find and safely delete orphaned files

Over time **images, videos and manuals** pile up whose game is long gone, plus **dead entries in the gamelist.xml files**. The clean-up scanner finds them:

- You choose **which systems** are scanned. Nothing is changed until you confirm.
- The scan recognises ROMs **in subfolders** and with **umlauts**, so nothing is wrongly reported as orphaned. It is also built for **very large collections**.
- If your NAS is entered but not connected right now, **the tool does not scan**, so nothing is reported as orphaned by mistake.

**You see every file before deleting it:** when you select a file in the list, a window on the right shows the **preview**: the image, a still frame of a video or the start of a text, plus size, location and the **reason** why the file counts as orphaned.

- **"All images"** and **"All videos"** open the list across **all systems** with A. You tick only with X or the box.
- In a system's list, a tick on **videos** shows only videos, a tick on **images** shows only images. With no tick or all ticks you see everything.
- Before cleaning up, the tool shows a **summary with examples**. **"Look first"** lets you check the ticked files once more.
- Everything goes to the **trash** first. Only afterwards do you decide whether to empty it.

<p align="center">
  <img src="screenshots/en/14_scanner_uebersicht.png" width="48%" alt="Clean-up scanner: overview">
  <img src="screenshots/en/15_scanner_liste_vorschau.png" width="48%" alt="List with preview">
</p>
<p align="center">
  <img src="screenshots/en/16_scanner_filter_video.png" width="48%" alt="Filter: videos only">
  <img src="screenshots/en/17_scanner_bestaetigung.png" width="48%" alt="Summary before cleaning up">
</p>

### 8. View logs

Instead of SSH and console: **all Batocera log files** can be read in the tool, with scrolling and **search**. Suspicious files are on top, errors are marked red. **Passwords are hidden.**

<p align="center">
  <img src="screenshots/en/18_logs_liste.png" width="720" alt="Log files">
</p>

### 9. Report and online error search

- **Create report:** one click saves all results as a text file, handy for forums and help requests. **Passwords, IP addresses and names are blacked out.**
- **Search an error online (QR code):** you type an error text and get a QR code. Your phone opens a ready-made search with it. Personal data is removed first here too.

### 10. Customise (Modifications)

Under **Modifications** you change Batocera, each time with a backup and a way to undo it:

- **Boot configuration**, **boot image and boot videos**
- **Screensavers**, **background music**, **themes**, **bezels**
- **Hide or delete systems**
- **Trash** for everything the tool removed
- **Clean-up scanner** (see above)

### 11. Uninstall

The Pflegecenter can be **removed completely**. Before you decide it states exactly what **will be deleted** (program, Ports entry with cover, settings, temporary files) and what **stays** (your backups, ROMs, save games, BIOS files). On request your backups are kept.

<p align="center">
  <img src="screenshots/en/20_deinstallieren.png" width="720" alt="Uninstall">
</p>

---

## Safety

- **Nothing happens without your confirmation.** The Quick test and all checks are read-only.
- **Before every change** to Batocera files a backup is made, and there is an **undo list**.
- **Deleted files** go to the **trash** first.
- **Credentials** (NAS, Wi-Fi) are only stored if you want that, and are **blacked out** in logs and reports.
- The tool **does not download BIOS files** and **never changes your ROMs**.

## Notes

- Developed for **Batocera 39 to 44**.
- The Italian translation is partly machine-translated. Improvements are welcome.
- Please report bugs or wishes as an **issue**, and attach the **report** from the tool (passwords and IP addresses are blacked out in it).

---

<p align="center"><b>Created by DeLorean23</b></p>
