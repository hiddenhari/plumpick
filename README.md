# Plumpick

Fast keep/delete culling for large batches of generated images. Open a folder, press a key per image, move on.

**Status: early WIP (roughly milestone M1).** The roadmap is in [PLAN.md](PLAN.md). This is a personal hobby project, built in Python through M4, then re-assessed (a Rust or C++ rewrite is possible).

## Current state

- Open a folder (pass it on the command line, or pick it in a dialog). Images in it and its subfolders are listed: each folder's images sorted by name, then its subfolders in name order. `_rejected/`, `_kept/`, hidden folders and links are skipped. The status bar shows the path relative to the opened folder.
- Open an image file instead, and its folder opens at that image. On Windows, right-click an image → **Open with** → **Choose another app** → browse to `plumpick.exe`; after that Plumpick stays in the Open with list.
- On Windows, click the title-bar icon to open **Select folder…** or **Recent folders**. On other platforms, use the **Files** menu. Another folder opens in a separate window; reopening one already open brings its window forward. At most eight culling windows stay open; opening another closes the oldest.
- View one image at a time, scaled to fit the window, with EXIF rotation applied.
- Use the mouse to review: click the left or right edge of the image to move between pictures, right-click for marking options, or click on the buttons on bottom status bar.
- Mark each image as approve or delete. The image gets a green or red border, and the status bar shows the position, filename, and counts of approved, delete and undecided images.
- By default, approving or marking for deletion keeps the current image open. Enable **Settings → Auto-advance after marking** in the folder menu to move to the next image instead. This preference is saved.
- Undo / redo of marks.
- Decisions are saved to `.plumpick.json` in the folder as you go, so reopening the folder resumes where you left off.
- Commit (`Ctrl+Enter` or the **Commit…** button): files marked for delete go to the Recycle Bin or a `_rejected/` subfolder (the last choice is remembered), and approved files can optionally be moved to `_kept/`. Files from subfolders keep their subfolder inside those (`a/x.png` → `_rejected/a/x.png`). Existing files are never overwritten. Afterwards the view jumps to the first undecided image. Commit can't be undone from the app, but nothing is permanently deleted.
- Supported: `.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`, `.gif`.

| Key | Action |
|---|---|
| `→` / `Space` / `D` | next image |
| `←` / `A` | previous image |
| `K` / `↑` / `W` | approve |
| `X` / `↓` / `S` / `Delete` | mark for delete |
| `R` / `End` / `/` | clear the mark |
| `Ctrl+Z` / `Ctrl+Y` | undo / redo |
| `Ctrl+Enter` | commit |

## WIP

- Background prefetch and an image cache. Each image is currently decoded from disk when you navigate to it.
- Thumbnail grid and filmstrip~~, with filters~~.
- Zoom, remappable shortcuts, drag-and-drop.


## Requirements

- Python 3.14 (see `.python-version`) and [uv](https://docs.astral.sh/uv/)
- Windows is the development platform. Linux and macOS are untested.
- Runtime dependencies (installed by uv): `pyside6-essentials`, `pillow`, `pillow-heif`, `send2trash`.

## Setup on a new machine

```sh
git clone https://github.com/hiddenhari/plumpick.git
cd plumpick
uv sync          # creates .venv with the right Python and all dependencies, including pytest
```

If uv can't find Python 3.14 it will download it. If PySide6 has no wheel for your Python version, change `requires-python` in `pyproject.toml` and the version in `.python-version` to one it supports.

## Run

```sh
uv run plumpick                    # opens a folder picker
uv run plumpick path/to/images     # opens that folder directly
uv run python -m plumpick path/to/images   # equivalent
uv run plumpick path/to/images/0042.png    # opens that folder at 0042.png
```

## Build an exe

```sh
uv run python scripts/build.py
```

This writes `dist/plumpick/`, about 100 MB, containing `plumpick.exe` and an `_internal/` folder. Ship the whole folder (zip it); the exe doesn't run on its own. Users don't need Python installed. Drag a folder or an image onto `plumpick.exe` to open it, or run the exe to get a folder picker.

The app icon is `src/plumpick/assets/plumpick.ico`, built from the pixel-art `assets/plum.png`, scaled with nearest-neighbour so it stays crisp. After changing the PNG, regenerate it with `uv run python scripts/make_icon.py` and commit the `.ico`; the build uses it as is.

## Release

Releases are built by GitHub Actions ([.github/workflows/release.yml](.github/workflows/release.yml)). To publish one:

1. Bump `version` in `pyproject.toml` (`uv version --bump minor`, or `patch`), commit and push.
2. Tag that commit with the same version and push the tag:
   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```

The workflow checks the tag matches `pyproject.toml`, runs the tests, compiles PyInstaller's bootloader from source (the prebuilt one is often flagged by antivirus), builds the exe on Windows, and publishes a GitHub Release with `plumpick-v0.2.0-windows-x64.zip` attached. Progress is in the repo's **Actions** tab. If it fails, fix the problem, then delete and re-push the tag (`git tag -d v0.2.0 && git push origin :v0.2.0`).

## Test

```sh
uv run pytest            # run everything
uv run pytest -v         # list each test
uv run pytest -k undo    # only tests with "undo" in the name
uv run pytest -x --pdb   # stop at the first failure and drop into the debugger
```

The tests cover `library.py` and `commit.py`, which have no Qt code, so they run without a display. There are no UI tests yet.

## Layout

```
src/plumpick/
  __main__.py          # python -m plumpick
  app/                 # startup: what to open
    app.py             # QApplication setup, folder/file choice, opens the window
    welcome.py         # the window that offers to open an image or a folder
  cull/                # the culling itself
    library.py         # image list, cursor, marks, undo/redo (plain Python, no Qt)
    commit.py          # applying marks: Recycle Bin / _rejected/ / _kept/ (plain Python, no Qt)
    commit_dialog.py   # the confirm dialog before a commit
    cull_window.py     # the single-image window and key bindings
    image_view.py      # the zoom/pan image widget
  assets/plumpick.ico  # app icon, generated by scripts/make_icon.py from assets/plum.png
tests/
  test_library.py
  test_commit.py
  test_image_view.py
```

`library.py` and `commit.py` have no Qt imports on purpose: it is easy to test, and the UI stays a thin layer on top of it.
