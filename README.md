# SprintNStrike downloads

This repository is the static download page for SprintNStrike. GitHub Pages publishes it after the `Deploy GitHub Pages` workflow runs. Put the large game files on a GitHub Release, not in the Pages repository.

Attach `SprintNStrike.run` and `SprintNStrike-windows.zip` to a release in this repository. The page links to the latest release. The Linux game is a self-extracting `.run` file. Download it, then run:

```sh
chmod +x SprintNStrike.run
./SprintNStrike.run
```

The Unity project archive and game downloads are ignored by Git. Releases support much larger assets than GitHub's browser repository uploader.
