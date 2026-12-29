# Changelog

## Unreleased

### Snapshot 0.2.1

- Corrected dark PNGs observed with HDR 2D in Forward+ and Mobile on SDR displays. Retained alpha for tested transparent HDR 2D captures. Unverified colour handling is flagged in the summary and JSON.
- Excluded internal node branches from node observations. Included area lights and an overflow row for other light types in the summary. Recorded editor-only and distance fade settings.
- Added separate timing status and reasons, image preparation details and PNG write status to the JSON. Existing captures are unchanged.
- Clarified the limits of 0.2.0 captures and the vertex-colour example in both languages.

### Earlier preview changes

- Renamed Renderer Diagnosis Sonar to Renderer Sonar. Godot now uses the new project name for its default user-data folder. Earlier outputs remain in the old folder.
- Added the manual F2 snapshot preview for editor-launched development runs. Each capture stores a PNG, Markdown overview and full JSON observations together.
- Added explicit limits to the snapshot overview and guide. Sampled settings do not establish renderer support or effect application, and light counts do not establish image contribution.

## 0.1.2

- Corrected the publisher attribution in the MIT copyright notice. Runtime behavior and diagnostic evidence are unchanged.

## 0.1.1

- Redesigned the seven-station observation scene as a compact 3D platform with readable labels, a clearer renderer/driver display and stronger visual contrast.
- Kept the same diagnostic shaders and safe toggle defaults, with fixed 1280x720 viewport scaling for comparisons.
- Reverified the updated scene and its controlled observation examples on Godot 4.8 desktop Forward+, Mobile and Compatibility.

## 0.1.0 (first candidate, not a separate GitHub release)

- Initial seven-topic observation scene, Japanese checklist, English summary, and independent compositor-depth CLI probe.
- Verified on Godot 4.8 Windows with D3D12 and OpenGL; see the verification log.
