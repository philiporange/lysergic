# Lysergic Usage Reference

Lysergic walks a directory tree and produces one JSON record per file: relative path, size, extension, MD5/SHA1/SHA256 hashes, and optionally filesystem metadata, Magika file-type detection and embedded media tags. It is available as the `lsd` command and as the Python class `lysergic.LSD`.

## Quick Start

```bash
pip install lysergic
lsd /path/to/directory -o scan.jsonl
```

This writes one JSON object per line to `scan.jsonl` and prints `Output saved to scan.jsonl` when finished.

From Python:

```python
from lysergic import LSD

for info in LSD("/path/to/directory").process_directory():
    print(info["relative_path"], info["hashes"]["sha256"])
```

## Installation

Requires Python 3.6 or newer. The only mandatory dependency is `tqdm`.

```bash
pip install lysergic
```

Optional extras (defined in `setup.py`):

| Extra | Installs | Enables |
|-------|----------|---------|
| `magika` | `magika` | `--magika` file-type detection |
| `media` | `mutagen` | Tags for mp3, m4a, m4b, mp4, flac, ogg, opus, ape, wav, mov |
| `video` | `pymediainfo` | Tags and duration for mkv, mp4, mov |
| `ebooks` | `ebooklib` | Dublin Core metadata for epub |
| `dev` | `black`, `flake8` | Formatting and linting |

```bash
pip install "lysergic[magika]"
pip install "lysergic[media,video,ebooks]"
```

`pymediainfo` needs the MediaInfo shared library on the system in addition to the Python package. Extractors whose dependency is not installed are silently skipped.

## Command Line Reference

```
lsd [-o FILE] [-c] [-m] [-t N] [--magika] [--eta] [--no-progress] [--salt STRING] [--disable-hashing] directory
```

Positional argument:

| Argument | Description |
|----------|-------------|
| `directory` | Root directory to scan recursively. |

Options:

| Option | Default | Description |
|--------|---------|-------------|
| `-o`, `--output FILE` | stdout | Write JSON Lines to `FILE`, one object per line. |
| `-c`, `--compress` | off | Gzip the output. Only takes effect together with `-o`; the file name is used as given (no `.gz` is appended). |
| `-m`, `--metadata` | off | Add filesystem metadata and, if extractor dependencies are installed, embedded media tags. |
| `-t`, `--threads N` | 1 | Number of worker threads. Values above 1 use a thread pool and results keep directory-walk order. |
| `--magika` | off | Identify each file's type with Magika. Fails with an import error if Magika is not installed. |
| `--eta` | off | Do not scan. Hash/inspect a random sample (up to 1000 files) and print an estimate of the total time. |
| `--no-progress` | off | Disable progress bars. |
| `--salt STRING` | empty | Text fed into each hash before the file contents. |
| `--disable-hashing` | off | Skip hashing; the `hashes` key is omitted. |

### Output behaviour

- With `-o`, each record is one compact JSON line. A progress bar ("Processing files") is shown unless `--no-progress` is given.
- Without `-o`, each record is printed to stdout as an indented, multi-line JSON object (not JSON Lines), and no progress bar is shown.
- Records are produced in the order given by `os.walk`; the scan covers every file under the directory, including hidden files.

### Record format

```json
{
  "relative_path": "docs/report.pdf",
  "size": 48213,
  "extension": "pdf",
  "hashes": {"md5": "...", "sha1": "...", "sha256": "..."}
}
```

- `relative_path`: path relative to the scanned directory.
- `size`: size in bytes.
- `extension`: lowercase, without the leading dot (empty string if none).
- `hashes`: present unless `--disable-hashing`. Files are read in 1 MiB chunks.
- `magika` (with `--magika`): object with `ct_label`, `score`, `group`, `mime_type`, `magic`, `description`.
- `metadata` (with `-m`): object with `created`, `last_modified`, `last_accessed` (strings from `time.ctime`), `owner` (numeric uid), `group` (numeric gid) and `permissions` (last three octal digits of the mode, e.g. `"644"`).
- `media_tags` (with `-m`, only when an extractor recognises the file and returns data), see below.

### Media tags

`media_tags` always has `container` (file extension), `tag_format` and `fields`; it may also have `duration_ms`, `chapters` and `has_cover_art`.

| Extractor | Extensions | `tag_format` | Fields that can appear |
|-----------|------------|--------------|------------------------|
| Mutagen (audio) | mp3, m4a, m4b, mp4, flac, ogg, opus, ape, wav, mov | `id3`, `mp4`, `vorbis`, `ape`, `riff` or `unknown` | `title`, `artist`, `album`, `album_artist`, `genre`, `date`, `track`, `track_total`, `disc`, `disc_total`, `language`, `publisher` (ID3/Vorbis/APE); `lyrics`, `encoder`, `composer` (MP4); `comment` (RIFF) |
| MediaInfo (video) | mkv, mp4, mov | `matroska` (mkv) or `mp4` | `title`, `album`, `artist`, `genre`, `date`; `duration_ms` |
| EbookLib | epub | `opf` | `title`, `author` (creators joined by ", "), `language`, `publisher`, `date`, `identifier` |

Extractors are tried in the order Mutagen, MediaInfo, EbookLib; the first one that returns data wins. For mp4 and mov files Mutagen therefore takes precedence when installed. `chapters` is reported only for ID3 files with chapter frames, `has_cover_art` only for ID3, MP4 and Vorbis-style tags. Extraction errors never stop a scan: the file simply gets no `media_tags`.

Example with `-m` on an MP3 (values illustrative):

```json
{
  "relative_path": "song.mp3",
  "size": 5242880,
  "extension": "mp3",
  "hashes": {"md5": "...", "sha1": "...", "sha256": "..."},
  "metadata": {
    "created": "Mon Jan  1 12:00:00 2024",
    "last_modified": "Mon Jan  1 12:00:00 2024",
    "last_accessed": "Mon Jan  1 12:00:00 2024",
    "owner": 1000,
    "group": 1000,
    "permissions": "644"
  },
  "media_tags": {
    "container": "mp3",
    "tag_format": "id3",
    "fields": {"title": "Song Title", "artist": "Artist Name", "track": 1, "track_total": 12},
    "duration_ms": 213045,
    "has_cover_art": true
  }
}
```

### ETA mode

`lsd DIR --eta` prints, in this order: `Estimated processing time:`, `Total files: N`, `Sampled files: N`, `Average time: X.XXXX seconds/file`, and `Total estimated time: HH:MM:SS ± HH:MM:SS`. The estimate is the mean per-file time of the sample times the file count; the margin is the sample standard deviation scaled by the file count over the square root of the sample size. The sample uses the same options (hashing, `--magika`, `-m`) as a real scan.

### Command examples

```bash
# Hash everything, print to the terminal
lsd ./photos

# Four threads, metadata and Magika, gzip-compressed output
lsd /data/documents -o scan.jsonl.gz -c -m -t 4 --magika

# Fast inventory with no hashing
lsd /data/archive -o inventory.jsonl --disable-hashing --no-progress

# Salted hashes
lsd ./photos -o salted.jsonl --salt "my-salt"

# Estimate how long a full scan would take
lsd /data/archive --eta
```

Read compressed output back with:

```python
import gzip, json

with gzip.open("scan.jsonl.gz", "rt") as f:
    records = [json.loads(line) for line in f]
```

## Python API Reference

```python
from lysergic import LSD
```

The package exposes `LSD`, `__program__` (`"lysergic"`) and `__version__` (`"0.2.0"`).

### `LSD(directory, include_metadata=False, num_threads=1, use_magika=False, show_progress=True, salt="", disable_hashing=False)`

| Parameter | Type | Meaning |
|-----------|------|---------|
| `directory` | `str` | Root directory to scan. |
| `include_metadata` | `bool` | Add `metadata` and `media_tags` (CLI `-m`). |
| `num_threads` | `int` | Worker threads; above 1 uses a `ThreadPoolExecutor`. |
| `use_magika` | `bool` | Load Magika and add a `magika` key. Raises `ImportError("Magika not found. Install with `pip install magika`")` if missing. |
| `show_progress` | `bool` | Enable tqdm progress bars. |
| `salt` | `str` | Prepended to file contents in every hash. |
| `disable_hashing` | `bool` | Skip hashing. |

Class constants: `BUFFER_SIZE = 1048576` (read chunk size), `SAMPLE_SIZE = 1000` (maximum files sampled for estimates).

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `get_file_properties(file_path: str)` | `dict` | Record for one file; `file_path` is relative to `directory`. |
| `get_all_files()` | `List[str]` | All files under `directory`, as relative paths. |
| `count_files()` | `int` | Number of files under `directory`. |
| `process_directory()` | `Iterator[dict]` | Yields a record per file; uses threads when `num_threads > 1`. The progress bar is only shown when `process_and_save` was called with an output file. |
| `process_and_save(output_file=None, compress=False)` | `None` | With a file name, writes JSON Lines (gzip if `compress`) and prints `Output saved to <file>`; without, prints each record as indented JSON. |
| `estimate_processing_time()` | `dict` | Keys `total_files`, `sampled_files`, `avg_time_per_file`, `total_estimated_time`, `error_margin` (seconds). Raises `statistics.StatisticsError` on an empty directory. |
| `LSD.save_to_jsonl(data_iterator, output_file, compress=False)` | `None` | Static. Writes any iterator of dicts as JSON Lines. |
| `LSD.format_time(seconds: float)` | `str` | Static. Formats as `HH:MM:SS`. |

### Library examples

```python
from lysergic import LSD

lsd = LSD("/data/music", include_metadata=True, num_threads=4)

# Stream records
for info in lsd.process_directory():
    tags = info.get("media_tags")
    if tags:
        print(info["relative_path"], tags["fields"].get("title"))

# Save to a gzip file
lsd.process_and_save("music.jsonl.gz", compress=True)

# Estimate
est = lsd.estimate_processing_time()
print(LSD.format_time(est["total_estimated_time"]))
```

Finding duplicates by hash:

```python
from collections import defaultdict
from lysergic import LSD

groups = defaultdict(list)
for info in LSD("/data/photos", show_progress=False).process_directory():
    groups[info["hashes"]["sha256"]].append(info["relative_path"])

duplicates = {h: p for h, p in groups.items() if len(p) > 1}
```

Custom extractors can be built from `lysergic.extractors`: subclass `BaseExtractor` (implement `supports(path, ext, mime)` and `extract(path)`), and wrap instances in `ExtractorRegistry`. `build_default_registry()` returns the Mutagen, MediaInfo and EbookLib registry used by `LSD`. `LSD` always uses the default registry.

## Configuration

Lysergic reads no environment variables and no config files. All settings are the command-line options or constructor arguments listed above.

## Tips

- Use `--disable-hashing` for quick inventories; hashing reads every byte of every file.
- Increase `-t` for slow or networked storage; hashing releases the GIL while reading, so threads help on I/O-bound scans.
- Use `--eta` before scanning a large tree.
- Redirecting stdout without `-o` yields pretty-printed JSON objects, not one record per line; use `-o` when you want JSON Lines.

## Troubleshooting

- `ImportError: Magika not found. Install with `pip install magika``: raised when `--magika` or `use_magika=True` is used without Magika installed. Install the `magika` extra.
- No `media_tags` in the output: the `-m` flag was not given, the relevant extra (`media`, `video`, `ebooks`) is not installed, or the extractor could not read the file. Extractor failures are swallowed deliberately.
- `statistics.StatisticsError` from `--eta`: the directory contains no files, so there is nothing to sample.
- `FileNotFoundError` or `PermissionError` mid-scan: a file was unreadable or disappeared (for example a broken symlink or a file without read permission); these errors are not caught and abort the scan.

## Known issues

- `setup.py` imports `lysergic`, which imports `tqdm` at import time, so installing from source fails if `tqdm` is not already present in the build environment.
- `requirements.txt` contains the line `magika>=0.1.0; extra == 'magika'`, which is extras syntax and not valid in a plain requirements file; the mutagen, pymediainfo and ebooklib dependencies are not listed there.
- `README.md` documents `--eta` and the other options but omits `--disable-hashing`; this file follows the code.
- Any unreadable file aborts the whole scan (see Troubleshooting).
