# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.1.0] - 2026-12-02

### Fixed

- `Elastic\Validator\JsonSchemaRuleMapper` maps a schema whose `minLength` equals `maxLength` to `Length(exactly: …)`; it used to throw `InvalidArgumentException` (`Use $exactly instead.`).

## [1.0.0] - 2026-10-25

Initial release.
