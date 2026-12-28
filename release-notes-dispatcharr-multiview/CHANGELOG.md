## [Unreleased]

### Fixed

- Fixed multiview streams failing to start with FFmpeg 9.
- Improved handling of failed or stalled stream startups, including limiting repeated retries and reporting startup errors.
- Cleaned up source connections and encoder processes when a multiview stops or fails.
