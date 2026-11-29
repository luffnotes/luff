# Luff

Luff is a beta app for paged notes, canvases, PDFs and EPUB books on Windows and Mac. Every note has a style you can
change later; when you export a PDF, it matches what's on screen. Your notes are stored on your computer and the app
works offline.

This repository holds releases (the update files) and issues. Luff is closed source and free for personal use under its
[licence](https://luffnotes.com/licence).

## Download

Get Luff only from [luffnotes.com/download](https://luffnotes.com/download), for 64-bit Windows 10 and 11 or Macs with
Apple silicon (macOS 13 or later).

An installed Luff updates itself when Automatic updates is on in Settings > About, and every update is signed and
checked before installing. The portable Windows version doesn't update itself. If you turn Automatic updates off, Luff
sends no update requests.

To check a download yourself, compare its SHA-256 hash against the `SHA256SUMS.txt` file in the release on Windows, or
the `.sha256` file on Mac.

Windows:

```
certutil -hashfile Luff-<version>-setup.exe SHA256
```

Mac:

```
shasum -a 256 Luff-<version>-mac-arm64.dmg
```

## Bugs and ideas

If something breaks or you have a suggestion, [open an issue](../../issues/new/choose) and pick Bug or Idea. Look
through the open issues first to see if someone already reported it, and leave a thumbs up if they did.

Because issues are public, don't attach notes or `.luff` files, and check your screenshots for personal details before
uploading them.

For a security problem, email us as [SECURITY.md](SECURITY.md) says and don't open a public issue.
