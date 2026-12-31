# Local macOS setup

Native macOS execution is pending verification. This release uses the existing local Node entry point. Remote host selection is scheduled for Phase 9.

Copy the source files together, excluding soc.sqlite, SQLite sidecars and backups for an independent save. Install Node.js 24, then open Terminal in the writable copy. Run node -v, node --test and node backend/server.js. Visit http://127.0.0.1:4173. Stop with Ctrl+C. No npm install is required.

To inspect a backup use a separate copy with SOC_DB=/absolute/path/to/copy.sqlite node backend/server.js. Do not merge live saves. Set CHROMIUM to an installed Chromium executable for the optional headless smoke test.
