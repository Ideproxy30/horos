<h1 align="center">Horos - DICOM Medical Image Viewer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2563eb?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Horos - DICOM viewer, radiology study review, medical image organization, clinical imaging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Horos on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Install in One Click</h2>

<p align="center">
  <a href="https://ideproxy30.github.io/horos/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Horos

Horos is a DICOM medical image viewer built on the OsiriX foundation, used by clinicians and imaging staff to open radiology studies, scroll through image series, and read reports alongside the scans. This build runs on Windows 10 and 11.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 16 GB |
| GPU | Integrated, 512 MB VRAM | Dedicated, 2 GB VRAM |
| Storage | 2 GB free | 20 GB SSD for local studies |
| Network | Local PACS reachable over LAN | Wired gigabit for large series |

## Recipes

### Recipe 1: Open a local DICOM folder as a study

Load a folder of exported DICOM files and view it as one study.

1. Choose File > Open and select a folder of DICOM files.
2. Pick the top-level folder rather than individual slices so the series group correctly.
3. Confirm the series list appears in the left panel and click a series to load images.

**Gotcha:** Folders mixing several patients will merge into one study list, so open one patient per folder.

### Recipe 2: Query a PACS and pull a prior study
​
Fetch an earlier exam from the hospital archive by patient ID.

1. Open the network panel with the Network button in the toolbar.
2. Select your configured PACS node and enter the patient ID in the query field.
3. Run the query, select the prior study, and click Retrieve.

**Gotcha:** The PACS must allow C-FIND and C-MOVE from your workstation IP, otherwise the query returns empty.

### Recipe 3: Compare two scans side by side

Display a current and a prior scan together for comparison.

1. Open both studies in the same viewer window.
2. Choose the two-series layout from the layout menu.
3. Drag the prior series into the second pane and link scrolling from the toolbar.

**Gotcha:** Linking scroll only aligns series of the same orientation, so match axial to axial.

### Recipe 4: Adjust window and level on a CT series
​
Change brightness and contrast to inspect soft tissue or bone.

1. Select a CT series in the viewer.
2. Pick a preset from the Window/Level menu such as Bone or Soft Tissue.
3. Drag with the mouse on the image to fine-tune window and level values.

**Gotcha:** Presets reset when you switch series, so reapply them after moving to a new series.

### Recipe 5: Export a study as JPEG or TIFF

Save images for a presentation or referral.

1. Open the study and select the series you want to export.
2. Choose File > Export and pick JPEG, TIFF, or PNG as the format.
3. Set the destination folder and click Export.

**Gotcha:** Anonymize patient data in the export dialog if the images leave the clinical network.
​
### Recipe 6: Add a report document next to a study

Attach a PDF or text report to the open study for later review.

1. Open the study you want to annotate.
2. Drag the report file onto the study in the database window.
3. Double-click the attached document in the viewer to read it alongside the images.

**Gotcha:** Attachments stay on the local machine and are not pushed to the PACS unless you send them separately.

## FAQ

### How do I set up a PACS connection in Horos?

Open the network settings panel, add a new node with the AE title, host, and port of your PACS, then save it so it appears in the query dialog.

### Which DICOM file types can Horos open?

Standard DICOM files from CT, MR, CR, DX, and other modalities open directly, including multi-frame files. Compressed transfer syntaxes are supported if the relevant codecs are installed.

### Can Horos burn a study to a DICOM CD or export a DICOMDIR?

Yes. Use the export options to write a DICOMDIR structure to a folder or removable media, which other viewers can then read as a standard study disc.

### How do I import a study from a CD into the local database?

Insert the disc, choose File > Import, and point Horos at the DICOM folder on the disc. The study is copied into the local database and appears in the study list.

## Notes

Horos is a project built on the OsiriX open-source codebase. macOS, Windows, and all other product names are trademarks of their respective owners. Clinical use requires appropriate institutional review and compliance with local medical imaging regulations.

<!-- m:a7f9803134 -->

