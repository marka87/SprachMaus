# SprachMaus – Projektstatus (Übergabe)

Stand: 2026-12-14, Branch `feat/prompt-writer` (1 Commit vor `main`, gepusht nach `origin`).

## 1. Zweck

Windows-Schreibassistent für Nicht-Muttersprachler. Der Nutzer markiert Text in einem beliebigen Programm (Outlook, Teams, Word, Browser) und drückt ein globales Tastenkürzel (Standard `Strg+Alt+S`). Ein schwebendes Fenster zeigt KI-Vorschläge (Gemini):

| Taste | Karte |
|---|---|
| 1 | Korrigiert (Grammatik, Artikel der/die/das, Fälle, Rechtschreibung) |
| 2 | Formell / Büro |
| 3 | Locker / Chat |
| 4 | Englisch |
| 5 | Prompt für KI – wird erst beim ersten Drücken erzeugt, zweites Drücken fügt ein |

Taste oder Klick ersetzt den markierten Text im Zielprogramm (Zwischenablage + simuliertes `Strg+V`). Dazu eine kurze Erklärung, was geändert wurde. UI-Texte und Kommentare sind deutsch.

## 2. Stack

- Python 3 (venv in `.venv`), nur Windows (nutzt `winreg`, Win32 `RegisterHotKey`)
- `PySide6` – UI (Overlay, Tray, Einstellungsdialog), Threads (`QThread`)
- `google-genai` – Gemini API; Modelle in `src/config.py` (`MODELS`): `gemini-3.5-flash-lite` (Standard), `gemini-3.5-flash`, `gemini-flash-latest` als Fallback-Kette
- `pynput` – nur noch Tastatur-Simulation (`Strg+C`/`Strg+V`), **nicht** mehr für den Hotkey
- `pyperclip` – Zwischenablage
- `python-dotenv` – Einstellungsdatei
- Dev: `pytest`, `pyinstaller` (beide **nicht** in `requirements.txt`, nur im venv installiert)

## 3. Starten, bauen, testen

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt pytest pyinstaller
.\.venv\Scripts\python main.py          # aus dem Quellcode starten (Tray-Icon erscheint)
.\.venv\Scripts\python -m pytest -q     # Tests (aktuell 17 grün)
.\.venv\Scripts\pyinstaller --noconfirm --onefile --windowed --name SprachMaus --runtime-tmpdir '%LOCALAPPDATA%\SprachMaus\runtime' --icon assets/sprachmaus.ico --exclude-module PySide6.QtWebEngineCore --exclude-module PySide6.QtWebEngineWidgets --exclude-module PySide6.QtPdf main.py
```

Ergebnis: `dist\SprachMaus.exe` (kein Python, keine Admin-Rechte nötig). `SprachMaus.spec`, `dist/`, `build/` sind in `.gitignore`.

Konfiguration: `%APPDATA%\SprachMaus\settings.env` (Schlüssel `GEMINI_API_KEY`, `HOTKEY` im pynput-Format wie `<ctrl>+<alt>+s`, `GEMINI_MODEL`). Wird über Tray → *Einstellungen …* gepflegt. Eine `.env` im Projektordner (Vorlage `.env.example`) wird nur beim ersten Start einmalig dorthin kopiert. API-Schlüssel kostenlos bei Google AI Studio. Ohne Schlüssel öffnen sich die Einstellungen beim Start automatisch.

## 4. Ordnerstruktur

```
main.py                  Einstieg: QApplication + SprachMausApp
src/app.py               Orchestrierung: Hotkey → Text holen → AIWorker (QThread) → Overlay → Einfügen
src/ai_service.py        Gemini-Aufrufe: improve_text (JSON mit 5 Feldern), write_prompt (Freitext), Modell-Fallback
src/clipboard_service.py Markierten Text per Strg+C holen, per Strg+V ersetzen
src/hotkey_service.py    Globaler Hotkey per Win32 RegisterHotKey (eigener Thread), parse_hotkey, is_hotkey_free
src/config.py            Einstellungen laden/speichern, Modell-Liste, Autostart (HKCU\...\Run)
src/ui/overlay_window.py Schwebefenster mit SuggestionCards, Tasten 1–5, Positionierung, Drag, Resize
src/ui/settings_dialog.py Einstellungsdialog (Hotkey-Dropdowns mit Frei/Belegt-Prüfung, Key, Modell, Autostart)
src/ui/tray_icon.py      Tray-Icon (Maus-Gesicht, gezeichnet), Menü: Test, Einstellungen, Beenden
assets/sprachmaus.ico    Programm-Icon der Exe
tests/                   pytest: AI-Parsing, Hotkey-Parsing, Settings-Roundtrip/Dialog, Prompt-Karte
README.md                Nutzer-Doku (deutsch)
TASKS.md                 Roadmap/Phasen mit Häkchen
```

## 5. Was gemacht wurde (und warum)

1. **MVP** (`e9c2824`): Hotkey, Overlay, Gemini-Korrektur mit JSON-Ausgabe, Tray.
2. **Standard-Hotkey `Strg+Alt+S`** statt `Alt+S`: `Alt+S` hat in Outlook Mails abgeschickt.
3. **Standardmodell `gemini-3.5-flash-lite` + automatischer Fallback** auf die anderen Modelle: schnell (<1 s) und robust, wenn ein Modell nicht verfügbar ist.
4. **Overlay-UI**: über dem Cursor, wenn dieser in der unteren Bildschirmhälfte ist; kompakt, ziehbar, Karten passen sich ohne Scrollen an, Größe per `QSizeGrip` änderbar.
5. **Bugfixes** (`2609cd1`):
   - Veraltete KI-Ergebnisse: Worker werden nicht mehr `terminate()`-t (unsicher), sondern laufen zu Ende; das Ergebnis wird verworfen, wenn es nicht mehr der aktuelle Worker ist (`worker is self._current_worker`).
   - Alt/Shift des Hotkeys werden vor dem simulierten `Strg+C` losgelassen, sonst kam `Strg+Alt+C` an (in Word z. B. ©).
   - Fehlender API-Key → sofortige klare Meldung statt drei Modell-Fehlversuchen.
   - `null`-Felder im Modell-JSON fallen auf den Originaltext zurück.
6. **Hotkey via Win32 `RegisterHotKey`** statt pynput-Listener (`59956a4`): Windows schluckt die Kombination, das Zielprogramm sieht sie nicht mehr. Belegte Kombinationen werden erkannt und gemeldet.
7. **Einstellungsfenster** + Speicherung in `%APPDATA%` (die Exe soll nicht in ihren eigenen Ordner schreiben müssen), **Autostart** über `HKCU\...\Run` (kein Admin).
8. **Standalone-Exe** mit PyInstaller, eigenes Icon (`940270d`).
9. **Prompt-Karte (Taste 5)** (`c4797c2`): schreibt Text als klaren KI-Prompt um. Wird nur auf Anforderung erzeugt, damit normale Korrekturen nicht langsamer werden. Fehler dabei setzen nur die Karte zurück; die anderen Vorschläge bleiben nutzbar.
10. **`--runtime-tmpdir %LOCALAPPDATA%\SprachMaus\runtime`**: Die Windows-Speicheroptimierung hat Dateien der laufenden Exe aus `%TEMP%` gelöscht → `[Errno 2]` (fehlende `cacert.pem`) bei KI-Aufrufen.

## 6. Verworfen / hat nicht funktioniert

- **pynput als Hotkey-Listener**: Tastenkombination erreichte trotzdem das aktive Programm (Outlook `Alt+S` = Senden). Ersetzt durch `RegisterHotKey`.
- **`Alt+S` als Standard**: Konflikt mit Outlook.
- **`QThread.terminate()` für überholte Anfragen**: unsicher und lief faktisch nie (`_current_worker` wurde nicht gesetzt). Ersetzt durch Verwerfen des Ergebnisses.
- **Prompt bei jedem Hotkey mit erzeugen**: verworfen, kostet Latenz für alle; jetzt on demand.
- **`.env` neben dem Programm**: funktioniert nicht sauber mit der Exe; jetzt `%APPDATA%`.
- **Exe-Entpacken nach `%TEMP%`** (PyInstaller-Standard): siehe Punkt 10 oben.

## 7. Offene Probleme und nächste Schritte

- **Zwischenablage wird nach dem Ersetzen nicht wiederhergestellt** (`ClipboardService.replace_selected_text` überschreibt sie). Höchste Priorität laut `TASKS.md`.
- **Branch `feat/prompt-writer`** ist gepusht, aber noch nicht nach `main` gemergt (kein PR geprüft/angelegt).
- `pytest` und `pyinstaller` fehlen in `requirements.txt` (evtl. `requirements-dev.txt`).
- `ClipboardService` erkennt "nichts markiert" nur per 0,5-s-Timeout; bei langsamen Programmen kann das knapp sein.
- `AIService._generate` fängt jede Exception und probiert das nächste Modell – auch bei z. B. ungültigem Key (dreifacher Fehlversuch, nur letzter Fehler sichtbar).
- Keine Tests für `app.py`, `clipboard_service.py` und `overlay_window.py` (außer Prompt-Karte); Verhalten in echten Programmen nur manuell geprüft.
- Roadmap (`TASKS.md`):
  - Phase 2: Live-Autokorrektur beim Tippen (Tastatur-Hook, lokales SymSpell/Hunspell, Mini-Vorschlagsleiste).
  - Phase 3.1: Englische Grammatikkorrektur mit Spracherkennung.
  - Phase 3.2: Eigenes Wörterbuch / Ignorierliste für Fachbegriffe.

## Hinweise für den nächsten Agenten

- Nur unter Windows lauffähig/testbar. Tests mit `.\.venv\Scripts\python -m pytest -q`.
- Bestehende Muster nutzen: neue KI-Funktion = Methode in `AIService` über `_generate(...)`, Aufruf in `app.py` über `_start_worker(...)` mit Verwerfen veralteter Ergebnisse.
- Commit-Stil: Conventional Commits auf Englisch (`feat:`, `fix:`), Nutzer-Doku auf Deutsch.
- Nie einen echten API-Key committen (`*.env` ist ignoriert).
