<h1 align="center">Photools Imatch - Digital Asset Management for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Photools Imatch - photo library software, metadata tagging, facial recognition, media versioning</i></p>

<p align="center"><img src="./assets/cover.png" alt="Photools Imatch on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🖱️ Windows Installer</h2>

<p align="center">
  <a href="https://amandazheng03.github.io/photools-imatch/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Photools Imatch
​
Photools Imatch is a Windows desktop digital asset management application by photools.com for organizing, tagging, and searching large photo and video libraries. It combines metadata editing, version stacking, and facial recognition in a single catalog-driven workspace.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU or network | DirectX 9 capable | DirectX 11 capable, SSD-backed catalog |
| Storage | 20 GB free for database and cache | 100 GB free SSD for database, cache, and thumbnails |
| Catalog size | 50,000 files per database | 500,000+ files per database |

## Recipes

### Recipe 1: Import a new folder into the catalog

Bring a fresh shoot into Imatch so files are indexed and searchable.

1. Open the Database menu and choose Add Folder to Database.
2. Select the source folder and confirm the folder scope.
3. Pick a folder relation (Physical or Virtual) in the import dialog.
4. Click Import and wait for the indexing and thumbnail pass to finish.

**Gotcha:** Virtual folders do not copy files, so deleting the catalog entry never touches your originals.

### Recipe 2: Write keywords to embedded metadata
​
Push your catalog keywords into the JPEG or TIFF files so other apps see them.

1. Select the files in the File Window.
2. Open the Metadata Panel and add keywords in the Keywords field.
3. Right-click the selection and choose Metadata, then Write Back.
4. Confirm the format list (EXIF, IPTC, XMP) in the write dialog.

**Gotcha:** Raw formats such as CR3 or NEF write to a sidecar XMP by default, not into the raw file itself.

### Recipe 3: Run facial recognition on a folder

Detect and tag people across an event folder.

1. Select the target folder in the Media and Folders panel.
2. Open the Commands menu and choose Face Detection.
3. Review the detected faces in the Face Manager and confirm or reject each match.
4. Assign unresolved faces to a person record and save.

**Gotcha:** Face detection runs best at 200px or larger, so tiny background faces are skipped by design.

### Recipe 4: Stack raw and JPEG as one version set

Keep the raw and JPEG pair together so they appear as a single item.

1. Select both the CR3 and JPEG files in the File Window.
2. Open the Commands menu and choose Create Version Set.
3. Name the set and mark the raw as the master version.
4. Optionally enable the Automatic Versions relation for future pairs.

**Gotcha:** Copying only the master version to another folder leaves the other versions behind unless you copy the full set.

### Recipe 5: Build a saved search for untagged photos
​
Find every image still missing keywords before delivery.

1. Open the Search Panel and switch to the Metadata tab.
2. Add a condition for Keywords, operator is empty.
3. Restrict scope to the current folder tree or the whole database.
4. Click Save Search and name it, then run it whenever needed.

**Gotcha:** A saved search only re-evaluates against current metadata, so run Write Back first if pending edits exist.

### Recipe 6: Rename and move files with a file name template

Reorganize a shoot into a dated folder and filename pattern.

1. Select the files in the File Window.
2. Open the Commands menu and choose Rename Files.
3. Choose the File Name Template and load a pattern such as date plus sequence.
4. Preview the result, then confirm the rename and move.

**Gotcha:** Renaming removes files from the catalog, so run a Database Relocation afterward to keep relations intact.

## FAQ

### How large can a single Imatch database grow?

Photools documents databases in the hundreds of thousands of files on 64-bit Windows, though performance depends on free RAM, SSD speed, and how many thumbnails and cache files are generated.

### Does Imatch modify my original raw files?

By default Imatch writes metadata into sidecar XMP files for raw formats and leaves the original raw bytes untouched. You control the write-back targets in the Metadata Panel settings.

### Can Imatch manage video files alongside photos?

Yes. Imatch catalogs common video formats, generates thumbnails, and lets you assign keywords and ratings, though some metadata write-back options are limited for proprietary codecs.

### How do version sets differ from regular stacks?

Version sets link related files such as raw and JPEG or an edited and original copy, and they survive renames. Stacks are simpler visual groupings that only affect how files display in the File Window.

## Notes

Photools Imatch is a commercial product of photools.com. Windows, JPEG, TIFF, and XMP are trademarks of their respective owners. Feature availability and dialog names may change between Imatch releases; consult the official documentation for your installed version.

<!-- m:ae772c95e1 -->

