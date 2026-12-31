# 📜 Changelog

All notable changes to **Pentecenter Trade Booster** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

- Mod description translated into 11 languages

## [1.3.0] - 2026-12-27

### Changed
- Removed the 4000 health override; both ships use vanilla health again.

## [1.2.0] - 2026-12-11

### Added
- Added Epholkion (Nile Skiff, GUID 154038) to the same cargo, speed, module, health, and build-time upgrades as the Pentecenter.

### Fixed
- Documentation now states the vanilla values (cargo 3, speed 4.77, health 500, build time 300 s) instead of rough estimates, and no longer claims faster turning (rotation speed is 50, vanilla 75 Pentecenter / 60 Nile ship).

## [1.1.1] - 2025-12-20

### 🐛 Fixed
- Corrected speed text to 30.0 in mod metadata and documentation to match assets.xml
- Updated release workflow and packaging docs

### 📦 Current Stats (Pentecenter)
- 📦 Cargo Slots: 9
- ⚡ Base Speed: 30.0
- 🔧 Module Slots: 2
- ❤️ Health: 4000
- ⏱️ Build Time: 10 seconds

---

## [1.1.0] - 2025-11-20

### ✂️ Changed - Scope Reduction
- **Focused exclusively on Pentecenter (GUID 37222)** - Removed all modifications to other Roman ships
- Trireme (37223) and Quinquireme (37224) now retain vanilla stats
- Simplified mod structure for better compatibility and stability

### 📝 Updated
- **modinfo.json**: Updated ModID to `super-ships-mod`, version to 1.1.0
- **Description**: Clarified that only Pentecenter is affected
- **Documentation**: Rewrote README.md and prd.md to reflect new scope

### 🎯 Current Stats (Pentecenter Only)
- 📦 Cargo Slots: 9
- ⚡ Base Speed: 24.0
- 🔧 Module Slots: 2
- ❤️ Health: 4000
- ⏱️ Build Time: 10 seconds

### 🎨 Improved
- Added emojis throughout documentation for better readability
- Enhanced README structure with clear sections and visual markers
- Improved installation instructions

---

## [1.0.0] - 2025-11-16 [DEPRECATED]

### ⚠️ Note
This version modified multiple ship types and has been superseded by v1.1.0's focused approach.

### 🚢 Added - Original Multi-Ship Enhancement
- Modified Pentecenter (37222) with enhanced trade capabilities
- Modified Trireme (37223) and Quinquireme (37224) combat stats
- Initial modinfo.json with basic metadata

### ⚡ Pentecenter Stats (v1.0.0)
- Cargo Slots: 9
- Base Speed: 24.0
- Module Slots: 2
- Health: 4000
- Build Time: 10 seconds

### 🗡️ Combat Ships (v1.0.0) [Now Removed]
- Trireme and Quinquireme modifications (details omitted as deprecated)

---

## 🔮 Planned Future Releases

### [1.2.0] - Planned
**Potential Balance Adjustments** (based on community feedback)
- Option to reduce speed to 6-8 for more balanced gameplay
- Option to adjust cargo to 6-8 slots if UI issues arise
- Alternative mod variant for "lite" version

### [2.0.0] - Under Consideration
**Extended Ship Collection** (if scope expands)
- Optional: Additional ship type enhancements
- Modular configuration system
- In-game settings integration

---

## 📋 Version Guidelines

### Version Format: MAJOR.MINOR.PATCH

- **MAJOR**: Breaking changes, complete redesigns, scope changes
- **MINOR**: New features, ship additions, significant balance changes
- **PATCH**: Bug fixes, documentation updates, minor tweaks

### Change Categories

- 🚢 **Added**: New features or ship modifications
- ⚡ **Changed**: Alterations to existing functionality
- ⚠️ **Deprecated**: Features marked for removal
- ❌ **Removed**: Deleted features or modifications
- 🐛 **Fixed**: Bug fixes and error corrections
- 🔒 **Security**: Security-related changes (rare for mods)
- ⚖️ **Balance**: Stat adjustments for gameplay balance

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes that will be documented here.

---

## 📝 Notes

- All dates use ISO 8601 format (YYYY-MM-DD)
- Each version links to its GitHub release when published
- Breaking changes are clearly marked with ⚠️
- Compatibility notes included for each version

[1.1.0]: https://github.com/peeweeh/anno-117-super-pertecenter/releases/tag/v1.1.0
[1.0.0]: https://github.com/peeweeh/anno-117-super-pertecenter/releases/tag/v1.0.0
