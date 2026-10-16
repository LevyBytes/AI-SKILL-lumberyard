# Generating Stars \.dat File: Generating Stars \.dat File, Generating Stars .dat File, File Format

<a id="source-generating-stars-dat-file"></a> <a id="source-generating-stars-dat-file-1"></a> <a id="source-file-format"></a>

Inside the Stars `.dat` file is the star data that drives sky rendering. Read this topic if you intend to alter that data; it presumes you're already comfortable producing binary files.

The star data sits at `Build\Engine\EngineAssets\Sky\stars.dat`. It gets loaded by the `CStars::LoadData` function, which is implemented in `CRESky.cpp`.

### File Format

A straightforward binary layout backs the Stars `.dat` file, so any editing tool can change it without much trouble. A header opens the file, and per-star entries follow it. The count of those entries is recorded in the header.

All types stored in little-endian format, float32 in IEEE-754 format.

The star data bundled in the SDK comes from real-world observations. As an alternative, you can lean on existing star catalogs to fill in this data for you.

These are the file's elements:

**Header (12 bytes)**

| Name | Offset | Type | Value |
| --- | --- | --- | --- |
| Tag | 0 | uint32 | 0x52415453 (ASCII: STAR) |
| Version | 4 | uint32 | 0x00010001 |
| NumStars | 8 | uint32 | Number of star entries in the file |

**Entry (12 bytes)**

| Name | Offset | Type | Value |
| --- | --- | --- | --- |
| RightAscension | 0 | float32 | in radians |
| Declination | 4 | float32 | in radians |
| Red | 8 | uint8 | star color, red channel |
| Green | 9 | uint8 | star color, green channel |
| Blue | 10 | uint8 | star color, blue channel |
| Magnitude | 11 | uint8 | brightness, normalized range |
