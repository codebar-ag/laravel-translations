# Changelog

All notable changes to `laravel-translations` will be documented in this file.

## Unreleased

### Breaking
- v14 supports PHP 8.5 and Laravel 13 only; PHP 8.4 is no longer supported.

### Changed
- Dependencies: no constraint or version changes this month; every direct dependency already allows its newest release.
- CI tests PHP 8.5 with Laravel 13; the release workflow also tags merged pull requests from forks.

## 1.0.0 - 2026-03-19

- first stable package release
- added validated translation fetch command with safer defaults
- added translation conversion command dry-run mode and improved replacement behavior
- aligned package config registration with `translations.php`
- refreshed README usage and configuration documentation
