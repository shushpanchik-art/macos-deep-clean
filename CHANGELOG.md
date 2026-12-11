# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] - 2026-10-14

### Added
- Initial release of macOS Deep Clean
- Smart cache cleanup (removes >100MB caches)
- Orphan detection and removal
- Multiple cleaning modes (full, quick, orphans, purge)
- Detailed cleanup reports
- Safe-by-default operations
- Comprehensive logging
- One-line installer
- Xcode cleanup support
- Homebrew cleanup integration
- Memory purge functionality

### Features
- **Cache Cleanup**: Intelligently removes large app caches while preserving critical system caches
- **Orphan Detection**: Finds and removes leftover data from deleted applications
- **Logs Cleanup**: Removes old system and user logs (>7 days)
- **Downloads Cleanup**: Removes old installers (.dmg, .pkg files >30 days)
- **Trash Cleanup**: Empties user trash
- **Xcode Support**: Cleans DerivedData, Archives, and old iOS DeviceSupport
- **Homebrew Support**: Removes old formula versions and caches
- **Memory Purge**: Frees up inactive and purgeable RAM

### License
- MIT License
