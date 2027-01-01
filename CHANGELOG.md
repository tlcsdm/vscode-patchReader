# Change Log

## [1.0.12] - 2027-01-01

### Changed
- Upgrade diff2html to 3.8.34

## [1.0.11] - 2026-12-30

### Changed
- Upgrade diff2html to 3.8.32

## [1.0.10] - 2026-12-29

### Changed
- Upgrade diff2html to 3.8.30

## [1.0.9] - 2026-12-15

### Changed
- Upgrade diff2html to 3.8.16

## [1.0.8] - 2026-12-14

### Changed
- Upgrade diff2html to 3.8.14

## [1.0.7] - 2026-12-11

### Changed
- Upgrade diff2html to 3.8.6

## [1.0.6] - 2026-12-10

### Changed
- Upgrade diff2html

## [1.0.5] - 2026-12-07

### Fixed
- Fixed an occasional first-open flash of dark theme in the Patch view for light VS Code themes. The active theme kind is now embedded in the initial webview configuration and applied to the body and diff2html renderer before the first diff paint.

## [1.0.4] - 2026-12-04

### Added
- New `tlcsdm.patchReader.showFileSummary` setting to toggle the diff2html file summary list (the file list shown above the diff). Changing it updates any open patch editors immediately.

### Changed
- Dark mode now uses diff2html's own GitHub-style color scheme (`.d2h-dark-color-scheme`) instead of ad-hoc overrides, so the file-status tags (`ADDED` / `CHANGED` / `DELETED`) are readable again. Previously the `CHANGED` tag kept a near-white background in dark themes, making its text hard to read.

### Fixed
- Prevented the Visual view from showing a blank white screen when the diff2html bundle is still loading (common on slower / mechanical disks): the editor now paints its UI first, renders the diff asynchronously, and waits/retries for the bundle instead of failing immediately.

## [1.0.3] - 2026-08-09

### Changed
- Refactored the webview so the diff renderer runs from standalone static assets (`media/patchViewer.js` and `media/patchViewer.css`) loaded via `webview.asWebviewUri(...)`, instead of embedding the ~350‑line client script and CSS inside a TypeScript template literal. The browser now receives the script verbatim, eliminating the class of escaping bugs (`\n`, `</script>`, ...) that repeatedly broke the inline script.

### Fixed
- Fixed a blank Visual view and an unresponsive Content tab caused by the inline client script failing to run when the surrounding template literal mangled its escape sequences. The diff now renders and the tabs respond regardless of the patch contents.
- The initial patch content is passed to the webview through a non-executable JSON data block (with every `<` escaped as `\u003c`), so patches that contain `</script>` or HTML comments can no longer abort the viewer.
- Vendored the `diff2html` webview assets (`media/diff2html/`) into the repository so they are always present when the extension runs from source (Extension Development Host), during tests, and when packaged. Previously these files were git-ignored and only generated at publish time, which left the Visual view blank whenever the assets had not been copied.

### Tests
- Replaced the inline-script validity test with checks that the shipped `media/patchViewer.js` parses as JavaScript and that the embedded initial content round-trips exactly (including `</script>` payloads).
- Added an end-to-end test that loads the shipped `diff2html` bundle and `media/patchViewer.js` into a DOM and asserts that a patch actually renders into the Visual view and that the Content tab switches, guarding against the "blank Visual tab" class of regressions.

## [1.0.2] - 2026-07-03

### Fixed
- Load bundled `diff2html` webview assets from `node_modules` when the copied `media` assets are unavailable during local development and testing

## [1.0.0] - 2026-01-30

### Added
- Initial release
- Custom editor for `.patch` and `.diff` files
- Two-tab interface: Visual diff view and raw content view
- diff2html integration for beautiful diff rendering
- Side-by-side and unified view modes
- Theme integration with VS Code (Light/Dark)
- Auto-render on content change
- Configuration option for default view mode
