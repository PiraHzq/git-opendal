# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.2](https://github.com/PiraHzq/git-opendal/compare/v0.4.1...v0.4.2) - 2026-09-04

### Fixed

- update schema test for webdav backend and run cargo fmt
- strip leading '+' from refspec and add force flag to Command::Push ([#13](https://github.com/PiraHzq/git-opendal/pull/13))

### Other

- add unit tests for webdav operator builder and credentials
- support webdav
- add unit tests for S3 operator builder ([#15](https://github.com/PiraHzq/git-opendal/pull/15))
- add release-plz workflow and configuration
