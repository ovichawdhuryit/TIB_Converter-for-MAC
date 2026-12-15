# TIB Converter

A small Mac app for getting files out of Acronis True Image `.tib` backups.

I had a full-disk `.tib` backup from an old Windows laptop and only a MacBook (M4) to open
it with. Acronis for Mac couldn't read it, and I didn't want to install Windows just to
copy a few folders. So I wrote this.

You open the backup, look through the folders, tick what you need, and copy it to your
Mac. It doesn't convert the whole backup first, so it only uses as much space as the
files you copy.

## Install

1. Download the zip and unzip it.
2. Double-click `Make DMG.command`. It builds `TIB-Converter.dmg` in the same folder.
   (If macOS won't open it, right-click it and choose Open.)
3. Open the dmg and drag TIB Converter into Applications.
4. The first time you open the app, macOS will probably block it because it isn't from
   the App Store. Go to System Settings > Privacy & Security and click "Open Anyway".
5. If it asks to install Command Line Tools, let it. The app needs the Python that comes
   with them. Open the app again afterwards.

## Use

1. Open TIB Converter and pick your `.tib` file.
2. A page opens in your browser with the partitions from the backup. The main Windows
   partition loads by itself. The first time can take a minute or two on a big drive.
3. Go into the folders (or search by name) and tick what you want.
4. Click "Copy to Mac...", pick a folder, and wait for it to finish.
5. Click Quit when you're done.

Everything happens on your own Mac. The page in the browser is served locally, nothing
is uploaded, and the backup file itself is never changed.

## If it only works when you're online

Check the `.tib` in Finder. If it has a little cloud icon, the file is in iCloud Drive and
not actually stored on your Mac. Right-click it, choose "Download Now" (or "Keep
Downloaded"), and wait until the icon goes away. Or move it out of Documents/Desktop to a
folder that doesn't sync.

## What it can and can't open

Works with:
- full disk or partition backups from Acronis True Image 2015 or newer, made on Windows
- a single `.tib` file without a password
- Windows (NTFS) partitions, including compressed and fragmented files

Doesn't work (yet) with:
- password-protected backups
- backups split into several files (`_v2.tib`, `_v3.tib` ...)
- incremental or differential backups, and `.tibx` files
- file-and-folder backups, or backups made by the Mac version of Acronis

If your backup is one of these, the app will say so instead of failing silently.

## For developers

The app is a shell script wrapped around a few Python files (standard library only),
inside `TIB Converter.app/Contents/Resources/`:

- `tib2img.py` reads the `.tib` structure. It can also turn whole partitions into raw
  images: `python3 tib2img.py convert backup.tib out/`
- `tibfs.py` reads data from inside the backup on demand, plus a read-only NTFS reader
- `browse.py` and `browser.html` are the browse-and-copy page

You can run `python3 browse.py backup.tib` directly on macOS or Linux too.

The `.tib` format isn't documented anywhere, so I worked it out from my own backup. The
short version: each partition is saved as zlib-compressed 256 KB chunks that only contain
the used parts of the disk, and there's an index at the end of each partition that says
where every chunk belongs. Acronis also stores an MD5 for every chunk, and the app checks
each one as it reads.

Thanks to [dennisss/acronis-tib](https://github.com/dennisss/acronis-tib) for the early
notes on the format.

## Reporting problems

Please don't attach your backup or files from it to an issue. They're your personal
data. The error message, your Acronis version and the kind of backup are usually enough.

## Note

This isn't an Acronis product and has nothing to do with the company. Acronis and
Acronis True Image are their trademarks. Keep your original backup somewhere safe. This
tool only reads it, but it comes with no warranty.

## License

MIT
