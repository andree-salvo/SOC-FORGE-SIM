# Windows

Use a writable local folder with Node.js 24 on PATH. Stop any previous server before upgrading. Run node scripts/backup.js from PowerShell in the project folder before changing code. The backup requires an existing save. Start with Start SOCForgeSIM.cmd or run node backend/server.js and open http://127.0.0.1:4173. If the browser opens too early, refresh once. Keep the terminal open. Ctrl+C stops the server.

PORT changes the Node listener. Open that port manually if customized. SOC_DB selects a separate SQLite file. Use a unique file per running process. A locked database often means another server is running. Keep the database on one device and out of simultaneous sync. The default Windows folder is under OneDrive, so review your own sync settings.

To verify recovery without overwriting the original, stop the server and copy a verified backup into a new empty directory. Set $env:SOC_DB to the absolute path of that copy before starting node backend/server.js. Compare reports and the saved profile. Continuing shifts catch up on first access. Remove-Item Env:SOC_DB restores the default for the next run.
