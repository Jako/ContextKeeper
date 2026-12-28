# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-12-28

### Fixed

- Don't disable the save button on new resources in writable contexts
- Don't disable the save, delete and duplicate buttons if `writable_contexts` is empty and `check_empty` is disabled
- Don't log a missing language string in the MODX error log at debug level
- Fix typos and wording in the English and German lexicon and in the documentation

## [1.0.3] - 2022-05-09

### Fixed

- Move the duplicated resources to the right context

## [1.0.2] - 2022-05-06

### Added

- Disable the delete button on the resource edit page

## [1.0.1] - 2022-05-04

### Added

- Disable the save button and optionally the duplicate button on the resource edit page
- Additional OnDocPublished/OnDocUnpublished events for handling publishing/unpublishing in the resource tree

## [1.0.0] - 2022-04-29

### Added

- First release
