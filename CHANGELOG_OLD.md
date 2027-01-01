# Older changes
## 1.1.1 (2026-10-03)
- (skvarel) Listed cloudPassword in protectedNative and replaced plain setTimeout in tools pulse helper (fixes #94)

## 1.1.0 (2026-09-26)
- (skvarel) Documented Autodarts v2 incompatibility for local throw detection
- (skvarel) Added optional cloud connection mode for Autodarts v2 throw events
- (skvarel) Documented how to find the Autodarts board ID for cloud / v2 setup

## 1.0.12 (2026-06-28)
- (skvarel) Fixed admin i18n labels flagged as untranslated by the repository checker (fixes #67)

## 1.0.11 (2026-06-10)
- (skvarel) Added meta object types for adapter and instance namespace

## 1.0.10 (2026-06-05)
- (skvarel) Migrated project rules from GitHub Copilot to Cursor rules
- (skvarel) Updated @alcalzone/release-script to 5.2.1 (fixes #59)
- (skvarel) Replaced plain setInterval() and setTimeout() with adapter-managed this.setInterval(), adapter.setTimeout() and corresponding clear methods (fixes #59)

## 1.0.9 (2026-05-25)
- (skvarel) Adapter requires node.js >= 22 now
- (skvarel) Updated @alcalzone/release-script und Plugins auf 5.2.0 aktualisiert (fixes #56)
- (skvarel) Downgraded @types/node auf ^22.0.0 heruntergestuft (fixes #56)

## 1.0.8 (2026-04-13)
- (skvarel) Removed react and mui
- (skvarel) Removed admin/style.css

## 1.0.7 (2026-03-01)
- (skvarel) CI/CD: Updated GitHub Copilot instructions template to version 0.5.7 with latest ioBroker best practices (fixes #21, #25)

## 1.0.6 (2026-02-28)
- (skvarel) TESTING: Fixed test cleanup issues - added settled flag to httpHelper for proper Promise handling and --exit flag to test script to prevent hanging tests

## 1.0.5 (2026-02-28)
- (skvarel) FIXED: Updated outdated dependencies - release-script packages to v5.1.x and admin globalDependency to v7.6.20 (fixes #23)

## 1.0.4 (2026-01-24)
- (skvarel) FIXED: Reverted to setState() from deprecated setStateAsync()

## 1.0.3 (2026-01-21)
- (copilot) FIXED: Use setStateAsync() instead of setState() for trigger resets in throw.js to ensure database reliability
- (copilot) ENHANCED: Corrected API endpoints in copilot-instructions.md - now documents /api/state, /api/config, /api/host, /api/version correctly
- (copilot) TESTING: Added comprehensive unit tests for core modules (throw, visit, config, trafficLight, httpHelper)

## 1.0.2 (2026-01-21)
- (copilot) ENHANCED: Refactored adapter code into modular architecture for improved maintainability and code quality – no functional changes for end users

## 1.0.1 (2026-01-20)
- (copilot) Enhanced: Updated all Node.js built-in module imports to use 'node:' prefix format for better clarity and security
- (skvarel) Fixed: Changlog error at readme.md
- (skvarel) Improved: FAQ because of the new structure
- (copilot) Fixed: State roles now comply with ioBroker standards - config states use `level.*` roles, read-only color uses `text` role

## 1.0.0 (2026-01-11)
- (skvarel) BREAKING CHANGE: All triggers to unified trigger.is structure
- (skvarel) Manual cleanup required**: Delete old autodarts.X.throw.is and tools. states after update
- (skvarel) Unchanged: tools.RAW, tools.config.url, all timers/functionality

## 0.8.3 (2026-01-06)
- (skvarel) Added: CHANGELOG_OLD.md
- (skvarel) Improved: Link to documentation added to the help section.

## 0.8.2 (2026-01-05)
- (skvarel) Fixed: ImageURL

## 0.8.1 (2026-01-05)
- (skvarel) Added: New DE/EN adapter documentation under `/docs` with separate pages for all config tabs (Options, Mappings, Tools addon integration, Help & FAQ).
- (skvarel) Improved: Main README cleaned up and linked to the new documentation (badges, feature overview, configuration section).
- (skvarel) Improved: Clarified Tools addon integration flow (Simple-API requirements, generated URLs, WLED usage).

## 0.8.0 (2026-01-04)
- (skvarel) **Added**: New **TOOLS ADDON INTEGRATION** tab and runtime-generated URL states under `tools.config.*` for browser-based integrations (e.g. Tools for Autodarts).

## 0.7.3 (2026-01-03)
- (skvarel) **Fixed**: Adapter Checker Warnings

## 0.7.2 (2026-01-03)
- (skvarel) **Fixed**: Copyright Year

## 0.7.1 (2025-12-31)
- (skvarel) **Changed**: Reduced reconnect delay after offline.

## 0.7.0 (2025-12-31)
- (skvarel) **Added**: New `status.boardStatus` state. Status indicator of board event (e.g. `"Stopped"`, `"Calibration finished"`, `"Started"`).

## 0.6.3 (2025-12-30)
- (skvarel) **Improved**: Connection handling now uses `info.connection` and clearly marks the adapter as offline when the Autodarts Board Manager is not reachable (including better timeout/ECONNRESET handling).
- (skvarel) **Changed**: Reduced log noise when the board is offline – only one warning is logged when the connection is lost, subsequent timeouts are written as debug messages.
- (skvarel) **Improved**: Minor tweaks to the HELP & FAQ tab texts and configuration descriptions.

## 0.6.2 (2025-12-29)
- (skvarel) **Improved**: Settings page reworked to use three tabs (`OPTIONS`, `MAPPINGS` and `HELP & FAQ`) for better clarity.

## 0.6.1 (2025-12-29)
- (skvarel) **New**: Settings page reworked to use two tabs (`OPTIONS` and `MAPPINGS`) for better clarity.
- (skvarel) **New**: Mapping of ioBroker objects for board light and board power in the **MAPPINGS** tab.
- (skvarel) **Improved**: Layout of the configuration page (field widths, spacing, texts) for a more symmetric and clean UI.
- (skvarel) **Improved**: Updated option descriptions in the admin UI.

## 0.6.0 (2025-12-28)
- (skvarel) **Added**: New throw.isMiss state to detect and trigger automations on missed darts (including auto-reset via triggerResetSec).
- (skvarel) **Added**: New throw.isDouble state to detect and trigger automations on double segments (including auto-reset via triggerResetSec).

## 0.5.1 (2025-12-28)
- (skvarel) **Fixed**: Hardware light/power mapping now respects configured target IDs and works on all systems.

## 0.5.0 (2025-12-28)
- (skvarel) **Added**: Bidirectional hardware control states `system.hardware.light` and `system.hardware.power`
- (skvarel) **Added**: Configuration options to map light/power states to external ioBroker states (e.g., 0_userdata)
- (skvarel) **Changed**: Hardware states now support read/write operations for full automation integration

## 0.4.0 (2025-12-28)
- (skvarel) **Changed**: Restructured system information into dedicated `system.hardware`, `system.software` and `system.cams` channels.
- (skvarel) **Added**: New software info states (`desktopVersion`, `boardVersion`, `platform`, `os`) and hardware info states (`kernelArch`, `cpuModel`, `hostname`).
- (skvarel) **Added**: Camera configuration states `system.cams.cam0/1/2` containing JSON with width, height and fps.
- (skvarel) **Changed**: Adapter configuration for polling interval and triple trigger thresholds is now fully driven via jsonConfig (dropdowns and number fields).
- (skvarel) **Removed**: Experimental light/power alias mapping from internal logic (no user-visible feature was released).

## 0.3.3 (2025-12-27)
- (skvarel) **Changed**: Configuration fields interval and triggerReset now use seconds instead of milliseconds in the admin UI.

## 0.3.2 (2025-12-27)
- (DrozmotiX) **Enhanced**: Fixed all TypeScript type errors by adding proper type definitions for config properties
- (DrozmotiX) **Enhanced**: Refactored HTTP request handling - created reusable httpHelper module to eliminate code duplication
- (DrozmotiX) **Enhanced**: Converted HTTP callback-based requests to async/await pattern for better error handling
- (DrozmotiX) **Enhanced**: Improved connection state logging - now logs when connection is restored after being offline
- (DrozmotiX) **Enhanced**: Standardized async/await usage across all state change handlers for consistency
- (DrozmotiX) **Fixed**: Removed unused error variable in fetchVersion method
- (DrozmotiX) **Fixed**: Added proper error type checking in fetchConfig to prevent runtime errors
- (DrozmotiX) **Testing**: Added comprehensive unit tests for httpHelper module covering success, timeout, and error scenarios

## 0.3.1 (2025-12-27)
- (skvarel) **Changed**: Object creation now uses extendObjectAsync with proper roles and types instead of setObjectNotExistsAsync.

## 0.3.0 (2025-12-26)
- (skvarel) **Added**: Traffic light states (`status.trafficLightColor`, `status.trafficLightState`) mapped from Board Manager status (`Throw` / `Takeout` / connection errors).
- (skvarel) **Refactored code**: visit handling, throw handling (triple / bull) and traffic light logic moved to separate modules.

## 0.2.2 (2025-12-25)
- (skvarel) **Fixed** Some bugs

## 0.2.1 (2025-12-25)
- (skvarel) **Added**: Reset for triple and bullseye trigger added

## 0.2.0 (2025-12-25)
- (skvarel) **Added**: Datapoint for bulls-hit
- (skvarel) **Added** Maximun triple-hit flag score
- (skvarel) **Update** Config
- (skvarel) **Fixed**: Warning in log cleared

## 0.1.0 (2025-12-23)
- (skvarel) **Added**: States for visit score, current dart score, triple-hit flag with configurable minimum score
- (skvarel) **Added**: Camera configuration states (cam0–cam2)
- (skvarel) **Changed**: Cleaned up adapter logic and internal polling/timing
- (skvarel) **Changed**: Updated translations

## 0.0.14 - 0.0.2 (2025-12-21 - 2025-12-22)
- (skvarel) **Initial release** with multiple fixes for adapter checker compliance and documentation improvements
