SanskritAI Tutor - EXE Package
================================

This folder contains a portable, self-contained build of the SanskritAI Tutor
project. Nothing is installed and the original project folder is not touched.

CONTENTS
--------
SanskritAITutor.exe   - One-click launcher (starts backend + frontend, opens browser)
START.bat             - Alternative launcher
app/                  - Bundled runtime: Python 3.14, Node.js, backend, frontend, NLTK data, models
source/               - Complete project source code
docs/                 - Setup & execution steps, Tools Used, minimum machine requirements, security notes
logs/                 - Backend/frontend logs created on first run
README.txt           - This quick start

QUICK START
-----------
1. Double-click SanskritAITutor.exe (or run START.bat).
2. Wait for the console to report backend and frontend ready (first run may take
   1-3 minutes while Python/NLTK and the Next.js server start).
3. The app opens automatically in your default browser at http://127.0.0.1:3000
4. Press Ctrl+C or close the console window to stop the servers.

DEMO LOGIN (local accounts, created on first run)
-------------------------------------------------
Username: demo   Password: demo123   (student)
Username: admin  Password: admin123  (administrator)
You may also sign up for a new student account on the login page.

CONFIGURATION
-------------
Edit app\backend\.env if needed: set PORT (default 8005). To enable AI-powered
translation, add your own Groq API key (XAI_API_KEY) to app\backend\.env. Leave
XAI_API_KEY blank for local-dictionary translation only (offline capable). Never
share your API key.

AI translation (Groq / Deep Translator / MyMemory / LibreTranslate) requires an
internet connection. Lessons, games, dashboard, and local dictionary work offline.

MINIMUM MACHINE
---------------
Windows 10/11 64-bit, dual-core 2.0 GHz CPU (quad-core recommended), 4 GB RAM
(8 GB recommended), 3 GB free disk, ports 3000 and 8005 free. No Python, Node.js,
or admin rights required. Full details: docs\Minimum_Configuration.md

UNINSTALL
---------
Delete this folder.

DOCUMENTATION
-------------
- docs\Setup_and_Execution.docx / .pdf
- docs\Minimum_Configuration.md
- docs\Tools_Used.docx / .pdf
- docs\SECURITY_NOTES.md
