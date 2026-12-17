## IFC Viewer für Windows

IFC-Gebäudemodelle aus allen Richtungen ansehen, zoomen, schneiden und von innen begehen –
schnell und mit der Grafikkarte. Windows 10/11 (64 Bit), OpenGL 2.1, keine Administratorrechte.

### Installieren und aktualisieren

In **PowerShell** (Startmenü → „PowerShell“) eingeben:

```powershell
irm https://github.com/timelesstalesclassics/ifcviewer-windows/releases/latest/download/installieren.ps1 | iex
```

Das Skript lädt die neueste Version, prüft die Prüfsummen gegen das Manifest des Releases und legt
sie nach `%LOCALAPPDATA%\Programs\IFC Viewer` (je Version ein eigener Ordner) – mit Startmenü-Eintrag, „Öffnen mit“ für .ifc-Dateien
und Eintrag unter *Einstellungen → Apps* (dort auch entfernen). Ist Claude Desktop installiert,
fragt es, ob der IFC Viewer dort als Verbindung eingetragen werden soll.

**Updates:** in der App **?** (oder F1) → „Nach Updates suchen“ → „Jetzt aktualisieren“ →
„Neu starten“. Die App lädt nur nach Klick und spielt nur Versionen mit gültiger Signatur des
Herausgebers ein (signiertes Manifest). Jede Version liegt in einem eigenen Ordner; „Zurück auf …“
schaltet auf die vorige. Während eine Fräse (Saalburg) ein Programm abarbeitet, wird nichts
eingespielt. Das Skript oben kann jederzeit erneut laufen. **Lizenz:** in der Hilfe unten.

Die `ifcviewer.exe` lässt sich auch direkt herunterladen und starten; Windows SmartScreen warnt
dann, weil das Programm nicht signiert und selten geladen ist. Über das Skript kommt keine Warnung.

### Bedienen

Ziehen dreht, rechts ziehen verschiebt, Rad zoomt, Doppelklick setzt den Drehpunkt. B begehen
(W A S D, Maus), G Geschosse, C Schnitt, X Durchsicht, **0 oder „Ansicht zurücksetzen“** holt das
ganze Modell zurück ins Bild, F1 Hilfe. Dateien öffnen: „Öffnen“ (Strg+O), ins Fenster ziehen oder
Doppelklick im Explorer.

### Steuerung durch Claude (Claude Desktop)

Das Installationsskript trägt die Verbindung auf Wunsch ein. Von Hand: in Claude Desktop unter
*Einstellungen → Entwickler → Konfiguration bearbeiten* in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ifcviewer": {
      "command": "C:\\Users\\<Name>\\AppData\\Local\\Programs\\IFC Viewer\\ifcviewer.exe",
      "args": ["mcp"]
    }
  }
}
```

Der IFC Viewer muss geöffnet sein. Bei der ersten Anfrage fragt er im Fenster, ob Claude
steuern darf („Erlauben“/„Ablehnen“, Esc lehnt ab). Die Freigabe gilt, bis 10 Minuten keine
Anfrage kommt oder „Claude steuert ×“ oben rechts gedrückt wird. Claude kann Dateien aus
„Dokumente“ oder per vollständigem Pfad öffnen, Ansichten, Ebenen, Schnitt und Begehen setzen,
Bauteile suchen und auswählen (mit Eigenschaften) und Bilder der Ansicht ansehen. Die Verbindung
ist nur lokal (Named Pipe des angemeldeten Benutzers).

Einstellungen und Protokoll: `%APPDATA%\IFC Viewer`.
