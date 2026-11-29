NC Observer — Pipeline End Build (Windows)
1. Voraussetzungen (einmalig)
Node.js 22.12+ (für electron-builder 25) — prüfen: node --version
Windows 10/11, PowerShell
2. Pipeline
cd nc-observer-endbuild
npm install
npm run check     # muss grün sein, sonst NICHT bauen
npm start         # App testen: EXPORT / IMPORT / 81 / Timeline / Settings
npm run build:win # -> dist/NC Observer-Setup-3.0.0.exe
3. Output
Datei	Was
dist/NC Observer-Setup-3.0.0.exe	Installer (NSIS) — Installationsordner wählbar, Desktop- + Startmenü-Verknüpfung
dist/win-unpacked/	Unpacked-Version zum Direktstart
Optional portable ohne Installation:

npm run build:win-portable
4. Wenn der Build fehlschlägt
npm run check zuerst laufen lassen — sagt dir exakt, was fehlt.
node --version < 22 → Node updaten.
Antivirus blockt manchmal dist/ — Ordner als Ausnahme oder neu bauen.
npm install hängt → npm cache clean --force + nochmal.
5. Was in der App drin ist (v3)
ULTRA / CHESS / BRAIN / TT / 81 / TIMELINE / LOGBOOK / SETTINGS / MODULE
Sichere DOM-Erzeugung (kein innerHTML mit Variablen), Schema-v3-Validierung,
Electron IPC Export/Import, Browser-Fallback (Blob) wenn nur als HTML geöffnet.
