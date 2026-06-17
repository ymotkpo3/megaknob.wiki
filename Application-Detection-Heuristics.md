# Application Detection Heuristics

One of the major challenges is matching Windows audio sessions to meaningful user-visible applications.

Windows may expose multiple audio sessions for:

- The same executable
- Child processes
- Chromium-based browsers
- Electron applications

The project uses a heuristic approach.

## Data Sources

- Audio session information (PyCAW)
- Process information (psutil)

## Matching Criteria

Potential criteria include:

- Process executable path
- Process name
- Parent process relationship
- Window ownership
- Session persistence

## Goals

The objective is not perfect identification but consistent user experience.

Applications should remain stable between refreshes and preserve user expectations.