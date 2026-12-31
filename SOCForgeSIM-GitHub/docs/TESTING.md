# Validation

Use Node 24 and run node --test in the project folder. Tests create isolated saves. The baseline passed 12 tests. The expansion suite passed 21 on Windows. It covers scenario visibility, controls, career and training restrictions, SQLite restart, deterministic continuation, clock bounds, expiry, 12-hour retention, backup readback, scheduling, query grading, custody, incident-room assistance, mail, synthetic terminal observations, duplicate concurrent requests and origin rejection.

Run node tests/browser-smoke.js for the optional headless Chromium workflow. It defaults to Edge on Windows. Set CHROMIUM to an installed Chromium executable elsewhere. The test creates a temporary browser profile and temporary save. It needs a working renderer and available loopback port 44231. API tests use 44178 and 44232. The Windows browser run passed clock-in, weekend briefing, pause, mail report, terminal inspection, SIEM pivot, pin, evidence display, room update and shift sealing.

The pre-change snapshot passed SQLite integrity_check. Its state row matched the original byte for byte after testing. The SQLite backup API may change file header counters, so compare the state row rather than raw file hashes.

Still required before full acceptance: macOS and remote network tests, rollout with large histories, forced I/O failure, offline sleep and resume across OS power states, accessibility and visual review of all console tiers, full recovery rehearsal, provider outages if enabled and duplicate-reward validation for future replay. The long shift test checks bounds and correct expiry, not sustained system load.

## Dashboard validation

The Windows Edge smoke test covers 1672 × 941, 1366 × 768, 1024 × 768 and 390 × 844 with a temporary save, horizontal overflow checks, command lookup, KPI drill-down, legend toggling, scrolling and inspecting virtualized SIEM rows, monitoring views, all four console layouts, topology drill-down and the shift workflow. Set SOC_CAPTURE=1 to advance the test lab through six Guided steps and write dashboard-WIDTH.png files. The normal test skips screenshots and cleans up its own isolated database and browser profile after Edge exits. Native Safari, macOS, screen readers and long-duration GPU profiling remain unverified.
