# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


These track the only functional differences between SG/upstream and our own fork.


## [1.25.6-th.1.4.0] - 2026-12-24

### Changed

- Layout of dialog to use split in details panel so "Complete Version History" view now resizable and can be collapsed

### Fixed

- Details label not able to stretch horizontally


## [1.25.6-th.1.3.0] - 2026-12-23

### Added

- `format_publishes` hook `publish_item_tooltip_text` method for calculating the (Qt HTML) tooltip text for SG data of a publish item.
- `format_publishes` hook `format_history_publish` method for formatting each entry in "Complete Version History" view
- `format_publishes` hook methods for customizing the details label widget when a single item is selected:
  - `configure_publish_details` when selected a PublishedFile
  - `configure_folder_details` when selected a folder
  - `configure_blank_details` when selected item has no SG data related to it

### Changed

- Moved dialog's details label customization into the `format_publishes` hook
- Moved tooltip text calculation for publish items into the `format_publishes` hook
- Moved history publish formatting into the `format_publishes` hook


## [1.25.6-th.1.2.0] - 2026-09-17

### Changed

- config:entities: `filters` and `entity_type` now expand `context` variable via Python string `format(context=app.context)`
  - Any string entirely matching `{context.*}` without formatting/conversion specs, then it will be expanded to the expression's context value


## [1.25.6-th.1.1.0] - 2026-09-17

### Added

- `format_publishes` hook for customizing the formatting of folder/publish items' widget
    - Minimal for our own use, not fully test covered or documented for PR back to SG

### Changed

- Manual tag-to-release workflow to automatically create GitHub releases from `CHANGELOG.md` versions.

### Fixed

- Silenced unnecessary INFO log messages in `filter_publishes` hook.


## [1.25.6-th.1.0.1] - 2026-05-26

### Fixed

- Unnecessary executable permissions
- Removed conflicting custom pre-commit CI hook.


## [1.25.6-th.1.0.0] - 2026-05-26

### Added

- This CHANGELOG.md, CI for pre-commit and releasing upon tag


## [1.25.4-th.1.0.0] - 2025-11-14

### Added

- `publish_fields` settings for additional entity fields to fetch.
