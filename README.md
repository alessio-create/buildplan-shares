# buildplan-shares

Shared views from [Buildplan](https://github.com/alessio-create/buildplan), served by GitHub Pages at
https://alessio-create.github.io/buildplan-shares/.

**Every file under `s/` is encrypted** (AES-GCM, 256-bit key) on the computer that shared it, before it is uploaded. The
key is only in the link the client gets, after the `#`, and a browser never sends that part to any server: neither
GitHub nor anyone reading this repository can read a share. The file names are random and say nothing about what is
inside.

- `index.html` and `assets/`: the page that opens a link, decrypts the share in the reader's browser and shows it.
- `s/<random id>.json`: one share, `{ v, iv, data }`, unreadable without its link.

**This repository keeps only the current files.** Each update replaces its single commit ("update", force-pushed), so
there is no history: when a share is stopped its file is gone, with every older version of it, and its link stops working.
GitHub may keep objects no commit points to for a while, but no one has their ids.

Written by Buildplan; not meant to be edited by hand. License: GNU AGPL 3.0, like Buildplan.
