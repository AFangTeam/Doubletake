# Doubletake

Compare two cameras, one subject, side by side — and export the result straight into your video.

English · [简体中文](README.zh-CN.md)

**Photos only · macOS 26 or later · Build from source with Xcode.** The app uses a Chinese interface. [Build instructions](#build)

| Inside Doubletake | Exported JPEG |
| --- | --- |
| [![Doubletake’s A/B view at 160%, with the two photographic views of Yosemite Falls side by side and the zoom controls below.](examples/yosemite/workspace.jpg)](examples/yosemite/workspace.jpg) | [![Exported side-by-side detail of the riders below Yosemite Falls.](examples/yosemite/comparison-preview.jpg)](examples/yosemite/comparison.jpg) |

Both panes show the riders below Yosemite Falls at 160% zoom with the same pan. The left image was rendered from Doubletake’s A/B view with the sample photos loaded. Select the export on the right to open the full 7680 × 3893 JPEG from that view.

### Try the same pair

1. [Build and launch the app](#build). In a new document, choose the included [left](examples/yosemite/left) folder for track A and [right](examples/yosemite/right) for track B.
2. Click the photo on A, then ⌘-click the photo on B. Press **Space** to compare them. Use **+** to zoom and drag either pane to pan both.
3. Press **⌘S** in the comparison window, enter a name, and choose a destination. Open `comparison.jpg` in the new folder to see the view you saved.

The samples are cropped from the left and right exposures of Carleton Watkins’s *Yosemite Falls* stereograph (1871–1878). The scan has no camera EXIF, so the app shows file creation times for these two JPEGs. The Library of Congress lists no known restrictions on publication. [Source photograph and rights record](https://www.loc.gov/pictures/item/2006676207/)

## How it works

**1 · Point it at two folders.** Track A gets one camera's take, track B gets the other's. Every photo lands on a shared timeline by its EXIF capture time, so the two shoots line up chronologically instead of alphabetically.

**2 · Fix the clock drift.** Two cameras never agree on the time. One is thirty seconds fast; the other never left the factory timezone. Each track has its own time offset, dialed in with a jog wheel — drag to nudge, <kbd>Shift</kbd> for fine (10× slower), <kbd>Option</kbd> for coarse (10× faster), with a haptic tick as it crosses each whole second. Align once; the document remembers.

**3 · Find the pair.** From any photo, jump to the frame in the other track shot closest in time. That's usually the one you want.

**4 · Compare.** Both frames side by side. Zoom in and **pan both panes together** — hold <kbd>⌘</kbd> while dragging to move only one side when the framing doesn't match exactly. The EXIF overlay marks what actually *differs* between the two shots, so you're not eyeballing two full metadata dumps.

**5 · Export for the edit.** One command writes a named folder containing:

| File | What it is |
|---|---|
| `comparison.jpg` | Exactly what you're looking at — zoom and pan applied |
| `original_comparison.jpg` | Both frames untouched, laid out side by side |
| the two originals | Untouched, for the record |
| `comparison-info.json` | View parameters and EXIF summaries, so the frame can be reproduced later |

Split-view JPEGs have a 7680-pixel long edge. Curtain-view JPEGs have a 4096-pixel long edge. The other dimension follows the shape of the comparison area.

## Also does

- **Collapsible empty stretches** on the timeline, so a three-hour gap between sessions doesn't eat the whole view
- **Saved comparisons** — name an A/B pair, jump back to it later
- **Favorites** — heart the keepers, export them as a set
- **Trash originals** from inside the app; a RAW+JPG pair is one item, both files go together

## Formats

JPG/JPEG · HEIC/HEIF · PNG · TIFF · RAW (ARW, CR2, CR3, NEF, NRW, RAF, RW2, DNG, ORF, PEF, SRW, RWL, SRF)

A RAW and a JPG sharing a basename count as **one photo**, not two.

## Status

**Photos only.** Video files found while scanning are skipped and reported as a count — video support is deliberately out of scope for now.

The author uses Doubletake for photo comparisons. Build it from source to run it on your Mac. There is currently no signed binary release.

The source folder and the bundle identifier still say `Timeline`, the project's original name. That's deliberate: the document type `com.ericfang.timeline.compare` is baked into every `.timelinecompare` file already saved, and renaming it would orphan them.

## Build

Requires **macOS 26** and Xcode with the macOS 26 SDK.

```bash
git clone https://github.com/AFangTeam/Doubletake.git
cd Doubletake
open Timeline.xcodeproj
```

Then ⌘R. Set your own signing team under the target's Signing & Capabilities.

## Documents

A `.timelinecompare` document is a package holding `compare.json` — track config, time offsets, favorites, saved comparisons — plus security-scoped bookmarks to the two folders, so reopening it restores access to the originals without picking them again. **Photos are never copied into the document.**

## License

[MIT](LICENSE)
