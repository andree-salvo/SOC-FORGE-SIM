# UI audit and rollout

Single HTML entry point, classic scripts and style.css. The Node server allowlists static files. GET and POST /state return the public projection. No UI framework, package manager, icon or chart dependency. Never read the private database from the frontend.

Existing routes are in-memory page values. Forge selects one of four fixed-size, zoomed workbenches and handles f-* actions in app.js. Overview, Cases, SIEM, Case, Assets, Intelligence, Rules, Career and Reports use chrome and draw in ui.js. Operations, inbox and room dialogs share the global modal. Trainer overlays follow the selected case. Investigation helpers manage terminal history, queries and evidence. Browser storage holds lens and trainer preferences. Inconsistent brand colors, two navigation models, fixed desktop dimensions, inconsistent alert routing and little visibility of the shift and case context make switching between tools difficult.

1. Layer semantic tokens, local vector art and components over shared buttons, cards, tables, dialogs, icons and existing styles.
2. Build a responsive shell and searchable command menu. Keep role consoles accessible and retain action dispatch, document shortcuts and mentor context.
3. Match the supplied 1672 × 941 reference with a 16% rail, short panoramic illustration, shift summary, five metrics and aligned topology, case, advisor, trend, events and career panels. Use public records only. Add optional historical event metadata on new reports.
4. Apply shared styling across existing tools and use real event filters for monitoring views. Avoid unavailable tools and invented security metrics.
5. Connect objectives, assessment gates, profile, progression and debriefing to existing helpers.
6. Exercise API and UI tests with temporary saves, compare desktop and laptop captures and check responsive overflow, focus, motion and print styles.
