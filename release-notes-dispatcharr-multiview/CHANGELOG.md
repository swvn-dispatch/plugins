## [Unreleased]

### Added

- Added 29.97 and 59.94 fps output options.
- Added a two-minute diagnostic action that samples active multiviews without interrupting playback and provides a downloadable JSON report.
- Added a Refresh Settings action to update the settings display without restarting active streams.

### Changed

- Requires Dispatcharr 0.34.0 or later and uses its managed plugin capabilities and service lifecycle.
- Reorganized native settings into sections and replaced classic channel selectors with an ordered channel table.
- Migrate existing playlists, guide data, and custom backgrounds to persistent plugin data; store PyAV installations there as well.
- Improved playback smoothness with a small per-tile presentation buffer.
- Improved M3U and EPG regeneration handling, including overlapping requests and delayed refresh tasks.

### Fixed

- Fixed compositor startup and active-stream reloads in multi-worker Dispatcharr installations.
- Kept failed tiles reconnectable from the dashboard.
- Prevented concurrent settings updates from overwriting one another.
- Improved warnings for stream profiles that may drop multiview audio tracks.
- Avoided unnecessary automatic PyAV reinstallations and corrected the result when PyAV is already current.

### Security

- Restricted custom background file paths to the plugin data directory and added integrity verification for downloaded PyAV packages.
