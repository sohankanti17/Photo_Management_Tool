# PhotoVault v1 — Implementation Specification

## 1. Product goal

Build a small Windows application with a browser-based interface that helps a user clean and optimize personal photo folders with as few clicks as possible.

**Core workflow:** Select a folder → choose one action → review results → approve changes.

The application is local-first and works offline. It is not a photo catalog, cloud service, or Lightroom replacement.

## 2. Locked product decisions

- Platform: Windows 10/11 (Windows 11 is the primary target).
- UI: React + TypeScript in the user's default browser.
- Local backend: Python + FastAPI, bound only to `127.0.0.1`.
- Folder memory: Remember the last selected folder and restore it on next launch.
- Scan scope: Selected folder, with an option to include all subfolders. Default: include subfolders.
- Image support: Common formats plus supported RAW formats.
- Similarity: Balanced; exact duplicates, perceptual near-duplicates, and conservative visually similar grouping.
- Optimization: Support both separate optimized copies and replace-originals mode.
- Deletion: Manual approval only. Never automatically delete or move files.
- No accounts, cloud, tagging, albums, facial recognition, video management, or mandatory AI model.

## 3. Main screen

Keep the interface intentionally minimal.

### Header
- App name: PhotoVault.
- Selected folder path.
- Button: **Change folder**.
- Checkbox/toggle: **Include subfolders** (on by default).

### Four primary actions
1. **Find similar photos**
   - Exact duplicates and visually similar images.
   - Group candidates and recommend the best image.
2. **Find blurry photos**
   - Identify likely out-of-focus or motion-blurred images.
3. **Optimize photo sizes**
   - Resize/compress selected folder in bulk.
4. **Find large files**
   - List large images and show potential storage savings.

Also provide small links for **Settings** and **Activity**. Avoid a complex dashboard.

### Consistent action workflow
1. User selects or confirms the folder.
2. User clicks one action.
3. Show progress, current phase, and cancel control.
4. Show results as thumbnail cards with file name, path, dimensions, and size.
5. Preselect recommendations where appropriate, but do not apply destructive actions automatically.
6. User reviews and explicitly clicks the final action.

## 4. Folder handling

- Use a native Windows folder picker where practical; otherwise use a backend folder-selection dialog.
- Remember the last selected folder in a small local settings file.
- Allow changing the folder at any time.
- Include subfolders by default; allow the user to turn this off.
- Do not move, rename, or reorganize folders.
- Skip inaccessible folders and report them in a concise scan summary.
- Avoid scanning PhotoVault's own cache, output, backup, and quarantine directories.
- Handle disconnected external drives gracefully. Stop or pause the affected task and explain that the folder is unavailable.
- Never follow directory symlinks/junctions outside the selected root by default.

## 5. Supported formats

### Initial support
- JPEG/JPG, PNG, WebP, BMP, TIFF, GIF (first frame for analysis), HEIC/HEIF where decoder support is installed.
- RAW: DNG, CR2/CR3, NEF, ARW, RAF, ORF, RW2 and other formats supported by the installed RAW decoder.

### Rules
- Unsupported or unreadable files are skipped and reported; they must not crash a scan.
- RAW files may be indexed and previewed when decoding is available, but **must never be modified or replaced**. Optimization creates a JPEG (or other explicitly selected export) alongside the RAW original.
- Animated GIFs should not silently lose animation. For v1, preserve the original and do not optimize animated GIFs unless the user explicitly chooses a static first-frame export.
- Preserve aspect ratio.
- Preserve EXIF metadata where supported. Report when metadata cannot be retained.
- Keep original files unchanged during scanning and preview generation.

## 6. Find similar photos

### Detection stages
1. **Exact duplicates:** SHA-256 content hash.
2. **Near duplicates:** perceptual hash (pHash or equivalent), including resized/recompressed copies.
3. **Visually similar candidates:** use image similarity features conservatively. For v1, start with pHash plus normalized thumbnail/feature comparison; do not add a large AI model or embedding service unless tests show it is necessary.

Do not group photos solely because they depict the same broad subject (for example, two unrelated landscapes). Prefer missing a weak match over creating misleading groups.

### Group results
Each group should show:
- Group number and number of images.
- Thumbnail for each image.
- Filename and relative path.
- Dimensions and file size.
- Simple quality indicators: Good / Average / Poor.
- A recommended image to keep, clearly marked.

### Best-photo recommendation
Use a simple heuristic based on:
- Sharpness/focus.
- Exposure and clipping.
- Resolution.
- Noise/detail.
- File readability/integrity.

The score is advisory, not an objective measure of artistic quality. Do not make facial recognition a dependency.

### Review controls
- Default recommendation: keep the highest-quality candidate and mark other group members as suggested removals.
- User can change the keep selection.
- Provide **Select suggested removals**, **Clear selection**, and **Move selected to Recycle Bin**.
- Never remove files without the user's final confirmation.
- Exact duplicates may be preselected for review, but still require confirmation.

## 7. Find blurry photos

- Use OpenCV sharpness/focus measures (e.g. Laplacian variance) and additional checks where useful.
- Do not use one universal threshold for all images. Normalize or adjust thresholds for image dimensions and avoid treating intentional shallow depth-of-field or night images as definite failures.
- Classify results as **Likely blurry**, **Needs review**, or **No obvious blur**.
- Show thumbnails and allow full-size preview/zoom.
- Provide **Select likely blurry**, **Clear selection**, and **Move selected to Recycle Bin**.
- No automatic deletion.

## 8. Optimize photo sizes

### Default profile: Balanced
- Maximum long edge: 2560 pixels.
- JPEG quality: 85.
- Preserve aspect ratio.
- Preserve EXIF where supported.
- Skip files that are already below the size/dimension targets or would not benefit.
- Never upscale images.

### Optional simple profiles
- High Quality: 3840 px maximum long edge, JPEG quality 90.
- Balanced: 2560 px, JPEG quality 85.
- Space Saver: 1920 px, JPEG quality 80.

### Output modes
**A. Save optimized copies (default)**
- Create a sibling output folder named `PhotoVault_Optimized`.
- Reproduce the source folder's relative subfolder structure.
- Keep original filenames where there is no collision; avoid overwriting existing output files.

**B. Replace originals**
- Explicit opt-in for each optimization run.
- Never allow RAW replacement.
- Process to a temporary file first, validate it, and ensure the output meets the requested settings.
- Keep a backup of the original before replacement.
- Replace atomically where supported.
- Log each file operation and provide restore where possible.
- Skip a file if the optimized output is larger and there is no meaningful benefit.

### Format policy
- JPEG: JPEG output.
- PNG: lossless PNG by default; offer lossy conversion only as an explicit user choice.
- WebP: WebP output where supported.
- HEIC/HEIF and TIFF: preserve format where practical, otherwise offer JPEG export.
- RAW: export a rendered image; never alter RAW source.
- Animated GIF: preserve original by default.

### Preview before processing
Show:
- Number of files eligible.
- Total original size.
- Estimated output size (sample-based estimate; label it as an estimate).
- Chosen profile and output mode.

After processing, show actual bytes saved and skipped/failed files.

## 9. Find large files

- List image files above a default threshold of 5 MB.
- Allow sorting by size, filename, and dimensions.
- Show folder path, format, dimensions, and file size.
- This module identifies candidates only; it does not delete or compress automatically.
- Link to the optimizer for bulk compression.

## 10. Deletion and safety

- Use the Windows Recycle Bin for user-approved deletions (use a reliable Windows API/library; do not emulate deletion by silently removing files).
- Before moving files, show the number of files and total size and require confirmation.
- If Recycle Bin integration fails, do not permanently delete as a fallback. Show an error and leave files untouched.
- Provide an Activity view with operation date, action, file count, and result.
- For replace-originals optimization, retain recoverable backups and provide restore actions.
- Check that a file still exists and has not changed since scan before acting. If it changed, skip it and report why.
- Never delete originals as a side effect of scanning, thumbnail generation, or optimization.
- No bulk destructive action without an explicit confirmation step.

## 11. Minimal technical architecture

### Frontend
- React + TypeScript + Vite.
- Simple, responsive layout with thumbnail grid and clear progress states.
- No elaborate state-management framework unless needed.

### Backend
- Python + FastAPI.
- OpenCV for quality analysis.
- Pillow and/or libvips for image decoding and optimization.
- ImageHash for perceptual hashes.
- ExifTool and an available RAW decoder as optional bundled dependencies for metadata/RAW support.
- Use a small local JSON settings file for last folder and preferences.
- No database required for v1. Use temporary in-memory scan results and small local cache files only if needed.

### Local communication and security
- Bind API only to `127.0.0.1`.
- Use a random local session token.
- Validate browser Origin/Host and protect against cross-origin requests from other websites.
- Do not expose arbitrary filesystem read/write endpoints to untrusted requests.
- No telemetry, uploads, external APIs, or network dependency.
- The app must continue working without internet access.

### Background work
- Run scans and image processing outside the web request thread.
- Expose job status and progress to the UI (polling is sufficient for v1; WebSocket is optional).
- Support cancellation at safe checkpoints.
- Limit worker concurrency to avoid exhausting RAM/CPU.
- On application restart, abandon incomplete read-only scans safely. For file modifications, use a transaction log so interrupted operations can be reconciled.

### Packaging
- Package the Python backend and frontend for Windows.
- Launch from `PhotoVault.exe` or a simple Windows launcher.
- Open the local web UI in the default browser.
- Provide a clean shutdown mechanism.
- Keep settings/cache in the user's local application-data directory, not inside photo folders.

## 12. Suggested project structure

```text
photovault/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
├── backend/
│   ├── api/
│   ├── services/
│   │   ├── scanner.py
│   │   ├── duplicates.py
│   │   ├── blur.py
│   │   ├── optimizer.py
│   │   └── recycle_bin.py
│   ├── models/
│   ├── main.py
│   └── requirements.txt
├── tests/
├── packaging/
├── README.md
└── CLAUDE.md
```

Keep the code modular but do not introduce abstractions or infrastructure without a concrete need.

## 13. Implementation milestones

Build and verify one milestone at a time.

### M1 — Working shell
- Windows launcher, local FastAPI service, React UI.
- Folder picker, remember last folder, include-subfolders toggle.
- Basic recursive scan and progress display.

### M2 — Similar photos
- SHA-256 exact duplicates.
- pHash near-duplicates.
- Group review UI and best-candidate recommendation.
- Manual Recycle Bin action.

### M3 — Blurry photos
- Blur analysis and review grid.
- Full-size preview.
- Manual Recycle Bin action.

### M4 — Optimizer
- Balanced profile and optional profiles.
- Separate output mode.
- Replace-originals mode with backup and restore.
- Format-specific safeguards.

### M5 — Large files and polish
- Large-file listing.
- Activity history.
- Error handling, performance tests, Windows packaging.

Do not implement all milestones in one pass. Keep each milestone runnable and tested before moving on.

## 14. Acceptance criteria

PhotoVault v1 is acceptable when:

1. It launches on Windows and opens in the default browser.
2. It works without internet access.
3. It remembers the last selected folder after restart.
4. It scans the selected folder and, by default, its subfolders.
5. It can identify exact and near-duplicate images and present reviewable groups.
6. It can identify likely blurry images without automatically deleting them.
7. It can optimize supported images in bulk and show actual results.
8. It supports separate-copy and protected replace-originals modes.
9. RAW originals are never modified.
10. User-approved deletion sends files to the Windows Recycle Bin; failure never triggers permanent deletion.
11. Unsupported, corrupt, locked, or changed files are skipped and reported.
12. A failed file does not stop the rest of a batch.
13. The UI remains responsive during scans and processing.
14. The app does not alter folder organization or files unless the user explicitly requests an operation.

## 15. Instructions to Claude Code

- Prioritize simplicity and a working application over architectural sophistication.
- Do not add tagging, albums, accounts, cloud sync, facial recognition, video support, or a complex database.
- Do not add a large AI model for v1.
- Keep the number of screens and settings small.
- Make the common actions discoverable and one-click after folder selection.
- Always show a review step before deletion or replacement.
- Never silently fall back to permanent deletion.
- Add tests for file safety, duplicate grouping, optimizer behavior, and interrupted operations.
- Update `README.md` with setup, run, build, and troubleshooting instructions.
- Keep `CLAUDE.md` concise and aligned with this specification.
- At the end of each milestone, report what works, tests run, known limitations, and the next milestone. Do not claim unsupported format support; verify bundled codecs and dependencies on Windows.
