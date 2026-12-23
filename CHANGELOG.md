# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

## 1.1.1 - 2026-12-23

### Changed

- The channel writes no `kwtsms.log` file. After the update, delete `public/kwtsms.log` and any `kwtsms.log` in the project root.

## 1.1.0 - 2026-11-06

### Added

- Laravel 13 support.
- Integration name and version sent with requests.

### Changed

- Now depends on kwtsms/kwtsms-php.

## 1.0.0 - 2026-03-17

### Added

- KwtSmsChannel for sending SMS via kwtSMS.
- KwtSmsMessage fluent builder.
- Service provider with config publishing.
- Full test suite.
