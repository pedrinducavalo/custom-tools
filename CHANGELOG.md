# Changelog

Notable changes are listed below in chronological release order. The `0.5.0`
version is intentionally omitted because it is still under development.

## 0.4.0 - 2026-11-16

- Added memory utilities for byte operations, memory helpers, and object pools.
- Added rendering and sprite utilities, including `NativeSprite`.
- Expanded color and math helpers and reorganized extension/function modules.
- Updated the API reference and project documentation.

## 0.3.0 - 2026-11-13

- Reorganized the library under `tools.classes`.
- Added physics calculators, `Vector2`, `Size2`, `Rect`, `Color` and `Easing` abstracts, and lifecycle/position interfaces.
- Expanded boolean, collection, and date/time utilities, including easing-aware interpolation.

## 0.2.0 - 2026-11-10

- Reorganized utilities into `basic`, `iterables`, `math`, and `special` packages, with root namespace aliases.
- Added easing, geometry, time, and string utilities.
- Expanded interpolation, collection, and general utility APIs.

## 0.1.6 - 2026-11-08

- Added `BoolTools` for boolean conversion and transformation.
- Expanded `IntTools` with parity, range, wrapping, formatting, and random-value helpers.
- Added direct color interpolation and color-to-string conversion; retained frame-rate-adjusted color interpolation as `fixedLerpColor`.

## 0.1.3 - 2026-11-07

- Added `IntTools` with integer clamp, comparison, sign, and random-sign helpers.
- Restored frame-independent `FloatTools.lerp` and added frame-time-adjusted `FloatTools.fixedLerp`.

## 0.1.2 - 2026-11-07

- Added ARGB color creation, interpolation, and channel-reading helpers.
- Added `FPSUtil` frame-time utilities and float `min`, `max`, and `randomSign` helpers.

## 0.1.0 - 2026-11-06

- Removed `ArrayTools.find`, `ArrayTools.flatten`, and `MapTools.filter` because their names conflict with Haxe's `Lambda` extensions. Use the corresponding `Lambda` methods instead.

## 0.0.9 - 2026-11-04

- Minor fixes. The version-bump commit only changed release metadata.

## 0.0.8 - 2026-10-28

- Reworked `ArrayTools` and added the new `FloatTools` utility class.
- Updated the library layout and documentation.

## 0.0.5 - 2026-10-11

- Added `EnumTools` and the `CustomTools` project entry point.
- Moved the array and map utilities into the `tools` package.

## 0.0.4 - 2026-10-11

- Updated the Haxelib version metadata. No library code changed in the version-bump commit.

## 0.0.2 - 2026-10-10

- Expanded `ArrayTools` with `find`, `sample`, `pluck`, `unique`, `flatten`, and `without`.
- Translated the array utility documentation and examples into English.

## 0.0.1 - 2026-10-08

- Initial library version, providing array helpers for item access, shuffling, random selection, numeric operations, navigation, type checks, and cleanup.
