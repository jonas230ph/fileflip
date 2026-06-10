# File Flip

This repository stores files for the File Flip output folder.

The Chrome/Edge extension in the parent `CronJobButtonRunner` project can copy an Excel template into this folder with a next-day filename.

## Remote

```text
git@github.com:jonas230ph/fileflip.git
```

## Expected Use

1. Put Excel output files or related File Flip assets in this folder.
2. Commit changes from inside this folder.
3. Push to the standalone `fileflip` repository.

Example:

```bash
cd "/Users/jonasodones/Desktop/ExtensionPlugin/CronJobButtonRunner/File Flip"
git status
git add .
git commit -m "Update File Flip files"
git push
```

The parent extension repository intentionally ignores new files inside this folder so File Flip contents stay in this separate repo.
