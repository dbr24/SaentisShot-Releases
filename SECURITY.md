# Sicherheitsrichtlinie

## Unterstützte Versionen

Sicherheitsupdates gibt es für die jeweils neueste Veröffentlichung – die App
meldet sie von selbst.

## Schwachstelle melden

Bitte **nicht** über öffentliche Issues melden, sondern vertraulich über
GitHub: Reiter **Security** → **Report a vulnerability**. Der Bericht ist nur
für die Projektbetreuung sichtbar, bis eine Korrektur bereitsteht.

Nützliche Angaben: betroffene Version, Betriebssystem und Sitzungstyp
(X11/Wayland), Reproduktionsschritte, mögliche Auswirkung. Eingangsbestätigung
in der Regel innerhalb von 7 Tagen.

## Sicherheitsdesign

- **Lokal.** Bildverarbeitung, Historie und OCR laufen vollständig auf dem
  Gerät. Der einzige Netzwerkaufruf ist der Update-Check gegen die GitHub-API
  (in den Einstellungen abschaltbar). Beim Drucken sucht der Druckdialog des
  Systems nach Druckern im lokalen Netzwerk und gibt das Bild an den Drucker,
  den du wählst; macOS fragt dafür beim ersten Mal um Erlaubnis.
- **Keine Telemetrie, keine Analytics, keine Nutzerkonten.**
- **Aufnahmen sind privat.** Screenshots, Projektdaten, Vorschaubilder,
  Zwischendateien und die Protokolldatei werden mit Dateirechten 0600 in
  Verzeichnissen mit 0700 abgelegt – andere Nutzer desselben Rechners können
  sie nicht lesen. Was du mit «Exportieren …» bewusst herausgibst, bekommt die
  Rechte, die dein System neuen Dateien gibt.
- **Verdecktes bleibt verdeckt.** Was du im Editor verpixelst, weichzeichnest
  oder schwärzt, wird beim Speichern fest ins Bild geschrieben; auch in der
  bearbeitbaren Fassung steht es dann nicht mehr. Hattest du die Aufnahme schon
  vorher gespeichert, bleibt die Fassung davor noch als Vorversion auf deinem
  Rechner (*Einstellungen → Speichern → «Aufräumen»* entfernt sie).
- **Fehlerberichte gehen nur in die Zwischenablage.** Der Knopf «Bericht
  kopieren» an einer Fehlermeldung sammelt Version, Umgebung und die letzten
  Protokollzeilen erst beim Klick. Gesendet wird nichts; was du damit machst,
  entscheidest du.
- **Verifizierte Updates.** Downloads kommen ausschliesslich aus diesem
  Repository (Release-Dateien) und werden gegen die im Release hinterlegte
  Grösse und SHA-256-Prüfsumme geprüft. Installiert wird nie automatisch,
  sondern erst auf Klick – unter Linux über den Paketverwalter des Systems nach
  Eingabe des Passworts, auf dem Mac aus dem geöffneten Installationsabbild.
- **Prüfsummen selbst kontrollieren:** Jedes Release enthält `SHA256SUMS.txt`.
  Im Ordner mit dem Download:

  ```bash
  wget -qO SHA256SUMS.txt https://github.com/dbr24/SaentisShot-Releases/releases/latest/download/SHA256SUMS.txt
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```

---

<a name="english"></a>

# Security policy — English

## Supported versions

Security updates are provided for the latest release – the app announces it by
itself.

## Reporting a vulnerability

Please do **not** report security issues through public issues. Use GitHub's
private reporting instead: the **Security** tab → **Report a vulnerability**.
The report stays visible to the maintainer only until a fix is available.

Useful details: affected version, operating system and session type (X11 or
Wayland), steps to reproduce, and the possible impact. You can normally expect
an acknowledgement within 7 days.

## What the app does with your data

- **Everything stays on your device.** Image processing, the history and the text
  recognition (OCR) run entirely locally.
- **One network request only.** The app checks the GitHub releases for a newer
  version. It can be switched off in the settings. Nothing else leaves the
  device — no telemetry, no analytics, no user accounts. When you print, the
  system's print dialog looks for printers on the local network and hands the
  image to the printer you choose; macOS asks for permission the first time.
- **Updates are verified.** Downloads are restricted to this repository's
  release files and checked against the size and SHA-256 digest published with
  the release. The app never installs on its own, only after a click – on Linux
  through the system's package manager after you enter your password, on a Mac
  from the opened disk image.
- **Captures are private.** Screenshots, project data, thumbnails, temporary
  files and the log are created with file mode `0600` and their directories
  with `0700`. On machines with several user accounts nobody else can read
  them. What you deliberately hand out with “Export …” gets the mode your system
  gives new files.
- **What is hidden stays hidden.** Whatever you pixelate, blur or black out in the
  editor is burned into the image when you save; the editable version does not
  contain it any more either. If you had saved the capture before, the state
  before that stays on your computer as a previous version (*Settings → Save →
  “Clean up”* removes it).
- **Error reports only ever reach your clipboard.** The “Copy report” button on
  an error message gathers version, environment and the last log lines when you
  click it. Nothing is sent anywhere; what you do with it is up to you.
