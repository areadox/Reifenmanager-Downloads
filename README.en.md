# Reifenmanager (tyre manager)

[🇩🇪 Deutsch](README.md) · 🇬🇧 English

Manages customers' wheel sets in a tyre hotel: storage places, tyre data, summer and winter tyres, tyre changes,
appointment planner and printable storage receipts – as a program for Windows and Linux with a web interface that can be
reached across the whole company network.

> The program's interface is currently in German. This guide therefore gives the German labels as you see them on
> screen, with the English meaning in brackets.

## Download

You will find the current version under **[Releases](../../releases/latest)** (on the right of this page).
Reifenmanager is still in development, which is why versions carry a **0.x** number (e.g. 0.3.14).
If you still have the earlier Python version (2.x) or a 3.0.x test version installed, simply install the current setup –
your data is carried over, and from then on updates arrive automatically again.
These files are available there:

| File | Use |
|---|---|
| `Reifenmanager-Setup-<Version>.exe` | **Windows, recommended.** Installer with start menu entry, removal via the Windows settings and an update function in the program |
| `Reifenmanager-portable.exe` | Windows: single file without installation (e.g. for a USB stick) |
| `Reifenmanager-linux-x86_64-<Version>.tar.gz` | **Linux** (64-bit): program window and windowless server, see [Linux](#linux-package-with-program-window) |
| `install.sh` | Set up a **Linux server with one command**, see [Linux server with the install script](#linux-server-with-the-install-script) |
| `reifenmanager-server-linux-x86_64`, `Dockerfile`, `start.sh`, `compose.yml` | used by the install script or for Docker |

> **Note on Windows SmartScreen:** The programs are not digitally signed. On first start Windows may report
> "Windows protected your PC". Click **More info → Run anyway**.
> If Microsoft Defender reports a finding such as *Trojan:Win32/Bearfoos.A!ml*, see [Frequently asked questions](#frequently-asked-questions).

## Linux server with the install script

For a server, a VM (e.g. under Proxmox), a mini PC or a NAS running Linux (64-bit) – as root or with sudo:

```
curl -fsSL https://github.com/areadox/Reifenmanager-Downloads/releases/latest/download/install.sh | sudo sh
```

The script downloads the latest version (with checksum), creates the system user and the service `reifenmanager`
(starts automatically at boot), asks for an **admin user** and shows the addresses at which the web interface can be
reached (default port **8080**). Program: `/opt/reifenmanager`, data: `/var/lib/reifenmanager`.

| Call | Effect |
|---|---|
| `... \| sudo sh -s -- --port 8081` | use a different port |
| `... \| sudo sh -s -- --docker` | as a Docker container instead of a service (files and data in `/opt/reifenmanager-docker`) |
| `... \| sudo sh -s -- --deinstallieren` | remove service/container and program – the **data is kept** |
| `... \| sudo sh` again | updates to the latest version; port and settings are kept |

- **Updates** are then easily done in the browser: **Admin → Update** (downloads, checks and starts the new version automatically).
- **Forgotten admin password:** `sudo -u reifenmanager /opt/reifenmanager/reifenmanager-server --daten /var/lib/reifenmanager --admin-anlegen admin`
- **Log:** `journalctl -u reifenmanager` · Firewall: `sudo ufw allow 8080/tcp`
- **Together with Fahrzeugakte:** Both programs can run on the same computer/VM – Reifenmanager on
  port 8080, Fahrzeugakte on 8090. They have separate services, users and data folders.
- **Docker by hand:** put `Dockerfile`, `start.sh` and `compose.yml` into one folder and run `docker compose up -d --build`;
  data goes into the subfolder `daten`. A password for the main access can be set in `compose.yml`.

## Linux (package with program window)

Unpack the package `Reifenmanager-linux-x86_64-<Version>.tar.gz` (`tar xzf Reifenmanager-linux-x86_64-*.tar.gz`). It contains:

| File | Use |
|---|---|
| `reifenmanager` | Program window as on Windows – start it with `./reifenmanager`. Needs a graphical desktop and an up-to-date system (e.g. Ubuntu 22.04, Debian 12, Linux Mint 21 or newer) |
| `reifenmanager-server` | without a window, for servers, NAS or mini PCs; runs on any 64-bit Linux: `./reifenmanager-server --port 8080 --passwort GEHEIM` (`GEHEIM` = your password; more options with `--help`) |
| `reifenmanager.service` | Template for setting up a systemd service by hand (easier: [install script](#linux-server-with-the-install-script)) |
| `LIESMICH.txt` | Short guide (in German) |

The data is stored under `~/.local/share/reifenmanager` (selectable with `--daten` for the server) and is interchangeable
with the Windows version – simply copy `reifenlager.db` and `lizenz.txt`. To let other devices connect, open the port in
the firewall (e.g. `sudo ufw allow 8080/tcp`). In the Linux program window, "Jetzt aktualisieren" (Update now) opens the
download page (unpack the new package, replace the files – the data is kept). Servers installed with the install script or
Docker are updated in the browser under **Admin → Update**.

## First steps

1. Run the setup and follow the wizard (without administrator rights for your own user, or "for all users").
2. The program window shows **"Server läuft"** (Server running) and the **addresses on the network**, e.g. `http://192.168.1.20:8080`.
   Enter this address in the browser on any computer, tablet or phone on the network.
3. In the program window, set a password for the **main access** (Hauptzugang, default name `reifen`) and then
   create a separate login for each employee in the browser under **Admin → Benutzer & Rechte** (Users & permissions).
   Without a password and without users, anyone on the network can see and change the data.
   Access is unencrypted (HTTP) – please use it only on the internal network.
4. On first start the Windows firewall asks whether access should be allowed on the **private network** – please allow it,
   otherwise other devices cannot reach the page.
5. Under **Admin → Einstellungen** (Settings), enter your company's header and use **Lagerorte** (Storage locations) to define which places exist
   (e.g. places 1–50 = "Hall A, rack 1").
6. Use **+ Einlagern** (+ Store) to enter your first customer.

## Features

- Customer, phone, registration number, vehicle
- up to **two wheel sets per place** (e.g. 4 winter + 4 summer) with manufacturer, model, rim, **tread depth per tyre**
  and **tyre size/index per axle** – for mixed fitment (different size at the front than at the rear) simply fill in the rear axle
- **Quantity per set:** 1, 2, 3, 4 or **2×2** (2 front + 2 rear)
- **Status per set:** in storage or on the vehicle – visible at a glance in the storage plan: **green** empty,
  **blue** winter tyres, **yellow** summer tyres, **purple** all-season tyres, **red** occupied with unknown tyre type,
  **grey** all sets currently on the vehicle. A storage place holds **one wheel set (up to 4 tyres)** – the other set
  is on the vehicle; the program does not allow anything else. A diagonally split tile with ⚠ shows older data with two
  sets in storage, which you correct with a tyre change.
  Only **one set at a time can be on the vehicle**.
- **Tyre change:** search for customer, registration number or place, choose the set – the set fitted until now is automatically
  recorded as stored. The program asks for the **tread depth of the set going into storage**,
  so that the values in the database are always up to date. You also see the **set data** (manufacturer, model, size,
  index, rim, quantity) of both sets and can **correct** it right there. Each tyre has a checkbox **"erneuern"** (replace) –
  tyres marked this way appear on the **report list**, even if the tread depth is still sufficient (can be unticked under
  "Bearbeiten" (Edit), e.g. after the tyre has been replaced).
  If **only one set** has been saved so far, the tyre change asks for the **set coming off the vehicle**: which
  set is winter and which is summer, plus manufacturer, size, tread depth and so on – it is then stored straight away as the
  second set. If no set is to be stored (the customer takes the tyres away), simply choose "Kein Satz kommt ins Lager" (No set goes into storage).
- **Appointment planner:** appointments per day with a weekly overview, for customers with stored tyres (place number) or walk-in customers.
  The right set is chosen automatically (the one in storage, or according to the season) or can be selected freely.
  Each appointment has checkboxes for **balancing/washing winter tyres** and **balancing/washing summer tyres**.
- **Printable daily list and pick list** (A4, same layout): storage place, registration number, name, tyre size,
  washing and balancing with boxes to tick off. The **daily list** (Tagesliste) is sorted by time and contains all appointments;
  the **pick list** (Holliste) is sorted by storage place and contains only customers with stored tyres – for fetching everything in one round.
- Storage plan, list and search (customer, registration number, dimension, storage location …), CSV export for Excel
- **CSV import** in the program window or in the browser under **Admin → CSV-Import** (also on the Linux server): columns are
  detected automatically – restore a CSV export or take over customers from the DMS or an Excel table
- Printable **storage receipt** (Einlagerungsbescheid) with your own company header – **two copies** are always printed,
  one for the customer and one for the workshop (marked at the top right)
- **+ Einlagern** (+ Store) with a search for existing sets (place number, registration number or customer) – with buttons to open,
  edit, change tyres and make an appointment; if you type in an occupied place number, the form shows immediately whose tyres are there
- **Report list with season workflow:** all wheel sets in which a tyre has reached or fallen below the minimum tread depth
  (set separately for summer, winter and all-season; default 3 / 4 / 4 mm) or is marked for replacement.
  You work through them step by step before the new season – each stage has its own list:
  1. **Anrufen** (Call; printable **call list** with phone number and space for notes): enter the result – *wants new tyres*,
     *will drive this season on them* (disappears until next season and then comes back by itself), *not reached*
     (with "call again on") or *does not want any*
  2. **Bestellen** (Order): manufacturer, model, size/index, quantity, supplier, order number, price – the **order list** groups
     identical tyres (e.g. "205/55 R16 91H – 3 sets, 12 pieces"), then "Bestellt" (Ordered)
  3. **Lieferung offen** (Delivery pending): click "Geliefert" (Delivered) as soon as the tyres have arrived
  4. **Vormontieren** (Pre-mount; printable list with storage place): after pre-mounting, the set data is switched to the
     new tyres automatically
  5. **Termin vereinbaren** (Arrange appointment): create an appointment straight from the list
  6. **Erledigt** (Done): happens automatically with the tyre change
  Filter by season (e.g. only winter tyres in autumn) and "nur im Lager" (only in storage); the place page shows which stage a set is at
- **Tyre wear** (Listen → Reifenverschleiß, separate permission): from the tread measurements taken at each tyre change
  the program calculates how fast the tyres wear (mm per season, and per 1,000 km if the mileage is known), when the
  minimum tread depth is expected to be reached and whether one axle or side wears noticeably faster (a hint at
  tracking/suspension problems). There is also an evaluation **by tyre model** – which tyres last longest for your customers – and a
  small history on the place page. The report list has a tab **"Nächste Saison fällig"** (Due next season), so that you can approach
  customers a year in advance. For this, the **mileage** can optionally be entered at the tyre change
- **Season check** (Listen → Saison-Prüfung): during the current season, shows all wheel sets of that season that are still
  in storage – so the customer has not yet come in for the change (e.g. winter tyres in winter). Customers without an
  appointment are at the top and are marked red from a few weeks after the start of the season; **"Termin anlegen"** (Create appointment)
  takes you straight on. Season dates are set under Admin (default: winter from 1 October, summer from 1 April). The list has its **own
  permission**, which you can grant to individual users
- **Overdue storage** with filter by season
- **Start page "Heute"** (Today): today's appointments, how many customers to call, what has to be ordered, delivered and
  pre-mounted, and overdue sets – each one click away from its list
- **Archive:** "Platz freigeben" (Release place) no longer deletes the customer but moves them with their wheel sets to the **archive**
  (menu Listen → Archiv). If they come back, the search on "+ Einlagern" finds them – with "Zurückholen" (Bring back) they are given
  a free place again (with two sets you choose which one goes into storage)
- **Overdue storage:** sets that have been in storage for longer than a set period (default 12 months) or since a date of your choice
  without having been changed – with duration, printable
- **Users & permissions:** a separate login for each employee with the templates **Administrator**, **Mitarbeiter** (Employee:
  storing, tyre change, appointments, lists) and **Nur lesen** (Read only) – or tick individual permissions
  (storing, releasing places, tyre change, appointments, lists, season check, tyre wear, history, CSV export, admin). Sign-in through a login page,
  with "stay signed in" (30 days) if wanted; everyone can change their password under **Mein Konto** (My account)
- **Clear menu bar:** Lagerplan (Storage plan), Liste (List), Reifenwechsel (Tyre change), Termine (Appointments), drop-down menus **Listen** (Lists) and **Admin**,
  **+ Einlagern**, search and user menu – everyone sees only what they are allowed to; on a phone behind the ☰ button
- **Admin → Einstellungen** (Settings): header, minimum tread depths, period for overdue storage, start of season (winter/summer) and
  when the season check turns red – each with its default value and a **"Standardwerte"** (Defaults) button; plus update (Linux server),
  storage locations, licence, history and CSV export
- **Change history** (what was changed when and **by whom**, can be filtered by user) and **automatic daily backup**
- Update notice in the program with one-click installation

## Connection to simplyDMS (optional, from 0.3.26)

If you use simplyDMS, create a **pairing code** there under *Admin → Programme* (Programs; from 0.3.27) and paste it under
*Einstellungen → simplyDMS* – or enter the address, API key and fingerprint of the DMS certificate by hand.
simplyDMS can also install Reifenmanager directly on its own server, in which case it is already connected. Once connected,
Reifenmanager takes over the **users from simplyDMS** (sign-in with the simplyDMS password; local users and
the main access remain as emergency access; user management including names, staff number, phone and e-mail
is then handled entirely by simplyDMS) and can be **updated** from there (immediately or automatically at night). Then:

- **Storing:** *Kunde aus simplyDMS* (Customer from simplyDMS) – enter the registration number, and customer, phone and vehicle are filled in.
- When **storing** and at the **tyre change** you can choose an open DMS order for the vehicle; the storage or
  change is then added to that order as an item (with the price from the DMS if an article/labour number is configured).
- **Hand over existing data** (from 0.3.29): send the customers and vehicles of the stored wheel sets to
  simplyDMS with one click (*Einstellungen → simplyDMS*) – data is only added there, nothing is created twice.

Without this setting, Reifenmanager works on its own as before.

## Community version and company licence

- **Community version:** free of charge, up to **100 storage places**.
- **Company licence:** for more places. You receive a licence key and enter it in the program window under
  **"Lizenz eintragen"** (Enter licence), or in the web interface under **Lizenz** (Licence). From then on the licensed number of places applies.
- When a time-limited licence expires, all data is kept. The program then runs as the community version: places above 100 are **locked**
  (no longer visible or editable); their data is still included in the **CSV export**. With a new licence they can be used again immediately.
  The program reminds you to renew in good time before the licence expires.

## Updates

The program looks for a new version at start-up and reports it in the window and in the web interface.
**"Jetzt aktualisieren"** (Update now) downloads the installer and installs the new version; your data is kept.
(In the portable version and the Linux program window the button opens this download page.)
Linux servers set up with the install script or Docker are updated by an administrator in the browser under
**Admin → Update**.

## Frequently asked questions

**The page cannot be reached from another device.**
Check that the program is running on the server PC ("Server läuft") and that you are using the displayed IP address with the port
(not `localhost`). The Windows firewall must also allow access on the private network.

**Port 8080 is in use.**
Enter a different port in the program window and restart.

**Where is my data?**
In `%LOCALAPPDATA%\Reifenmanager` (database, settings, log). The program stores a daily backup there in the folder
`sicherungen`. If there is a file `portable.txt` next to the `.exe`, the data is stored in the folder of the `.exe` instead.

**How do I restore a backup?**
Close the program, copy the file you want from `sicherungen` to the data folder as `reifenlager.db`, start the program.

**I have new computers / want to move.**
Copy the data folder (at least `reifenlager.db`) to the new computer, install the program and start it.
The licence (`lizenz.txt`) is in the same folder.

**How do I import data from a CSV file?**
**In the browser** (from any PC, also with the windowless Linux server; administrators only): **Admin → CSV-Import**,
choose the file (up to 8 MB) and click **"Datei prüfen"** (Check file). A preview, the check result and the column mapping follow; after
changing the mapping click **"Neu prüfen"** (Check again), then **"… Plätze importieren"** (Import … places). Procedure, detection and backup are as described below for the
program window; in the history the import appears under the name of the signed-in user.

**In the program window** under **CSV-Import**, choose the file with **"Durchsuchen …"** (Browse) or simply drag it into the window
(alternatively `Reifenmanager.exe --import datei.csv`). The program reads it immediately:

- The character set (UTF-8 or Windows/ANSI) and separator (semicolon, comma, tab) are detected; the first line
  must contain the column headings.
- The columns are **mapped automatically** by their German headings (e.g. *Lagerplatz* → place, *Name* → customer, *Kennz.* → registration number, *Reifengröße* → dimension,
  *Reifengröße hinten* / *Index hinten* → rear axle, quantity also as "2x2",
  *Marke* → manufacturer). You can change this under **"Zuordnung der Spalten"** (Column mapping); if place or customer is missing, it opens by itself.
- A **preview** shows the first lines; below it you see how many places will be created and which lines have
  errors – this is recalculated with every change, and nothing is modified yet.
- **"… Plätze importieren"** takes over the data in a single step (if there is an error, nothing is changed);
  beforehand the program automatically creates a backup in the folder `sicherungen`. The result is then shown in the window; **"OK"**
  closes the message, and the card looks as it did before the import.
- Occupied places are skipped unless you tick **"Belegte Plätze überschreiben"** (Overwrite occupied places).

One line per wheel set; two lines with the same place make one customer with summer and winter tyres. The easiest way is
to use the format of the **CSV export**.

**How does the program know how long a set has been in storage?**
Each set remembers the date on which it went into storage (when stored, at the tyre change or when it is stored
again); it is shown on the place page under "Im Lager seit" (In storage since). For data from older versions it is determined from the
history at first start, otherwise the customer's storage date applies.

**What does "am Fahrzeug" (on the vehicle) mean?**
The customer is currently driving on this set. The place stays reserved for them; the other set can be in storage.
Only one set can be on the vehicle – at a tyre change the program sets the status correctly by itself.

**How do I set up users and what are they allowed to do?**
Under **Admin → Benutzer & Rechte**, enter a name and password, choose a template (or tick individual permissions) and click
**"Benutzer anlegen"** (Create user). Every signed-in user may view and print (storage plan, list, place pages, appointments, daily list);
everything else is governed by the permissions – buttons without permission are not shown at all. Users can be
locked, changed or deleted; the last administrator cannot lock themselves out.

**Signing out** is done via the user menu at the top right – on any device, including the PC the program runs on.

**I have forgotten my password.**
An administrator sets a new one under **Benutzer & Rechte**. If nobody has access any more, set a password for the
**main access** in the program window on the server PC – with it you always sign in as administrator.

**A customer collects their tyres and is not coming back – what do I do?**
On the place page, click **"Platz freigeben (Archiv)"** (Release place (archive)). The place is then free, and customer and wheel sets are in the **archive**
and can be brought back at any time. Only an administrator can delete them permanently.

**How does the preparation for the new season work?**
**Listen → Meldeliste / Saison** (Lists → Report list / Season), choose the season (e.g. winter) and work through the tabs from left to right:
print the call list and phone the customers, enter orders and place them together using the **order list**, tick off
deliveries, pre-mount, arrange appointments. The start page shows under **"Heute"** what is open at each stage.

**How do I do a tyre change?**
Menu item **Reifenwechsel** (or the button on the place page or in the appointment planner): find the customer, click
e.g. "❄ Winter ans Fahrzeug, ☀ Sommer einlagern" (Winter onto the vehicle, summer into storage), enter the measured tread depth of the stored set,
correct set data and tick tyres to **replace** if needed, then **"Reifenwechsel speichern"** (Save tyre change). You can then print the storage receipt directly.
The customer's open appointments up to today are automatically marked as done.

**How do I plan appointments and print the daily list?**
Menu item **Termine**: choose the day, enter date, time and storage place under "Neuer Termin" (New appointment), or use
**"Termin planen"** (Plan appointment) on the place page, and tick washing and balancing if needed. **"Tagesliste drucken"** (Print daily list) opens
the daily list (by time) in the same browser tab; at the top you can switch to the **pick list** (by storage place).
**"Drucken"** (Print) opens the print dialog, **"Zurück"** (Back) returns to the appointment overview.

**Microsoft Defender reports "Trojan:Win32/Bearfoos.A!ml" (or similar).**
The suffix **"!ml"** means that Defender considers the file suspicious purely on the basis of *machine learning* – it is
not the detection of a known piece of malware. New programs without a digital signature are often reported wrongly in this way.
Download the program only from this page. If you trust the file, go to
**Windows Security → Virus & threat protection → Protection history**, open the entry and choose **"Allow"** or
**"Restore"**. Please report the finding to us with the version number so that we can clear it up with Microsoft.

## Licence and liability

All rights reserved. The community version may be used free of charge; any further use requires a licence key.
The software is provided "as is" without warranty. In addition, back up your data regularly outside the computer.

Reifenmanager contains open-source libraries by other developers (permissive licences such as MIT, Apache-2.0, BSD).
You will find their licence notices in the program window under **Lizenz → "Lizenzen Dritter"** (Third-party licences), in the web interface via the link
**"Lizenzen Dritter"** at the bottom of every page, in the start menu (setup) and as `LIZENZEN-DRITTER.html` in the Linux package.
