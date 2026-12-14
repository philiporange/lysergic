# Lysergic

Lysergic is a directory scanning tool that walks a directory tree, computes file hashes (MD5, SHA1, SHA256), and optionally collects filesystem metadata, Magika file-type classifications, and embedded media tags. It provides both a command-line interface (`lsd`) and a Python API (`lysergic.LSD`).

## Installation

Requires Python 3.6+. Install with pip:

```bash
pip install lysergic
```

Optional extras enable file-type detection and embedded media metadata extraction:

```bash
pip install "lysergic[magika]"               # Magika file-type detection
pip install "lysergic[media]"                # mutagen: MP3/ID3, MP4/M4A/M4B, FLAC/OGG/Opus, APE, WAV, MOV
pip install "lysergic[video]"                # pymediainfo: MKV, MP4, MOV
pip install "lysergic[ebooks]"               # ebooklib: EPUB
pip install "lysergic[media,video,ebooks]"   # all media extractors
```

## Quick Start

Scan a directory from the command line using `lsd`:

```bash
lsd /path/to/directory
```

Scan with 4 threads, filesystem and media metadata, Magika detection, and gzip-compressed JSON Lines output:

```bash
lsd /home/user/documents -o output.jsonl.gz -c -m -t 4 --magika
```

### Command Line Options

- `-o, --output FILE`: Write JSON Lines output to `FILE` (default: pretty-printed JSON to stdout)
- `-c, --compress`: Compress output with gzip (used with `-o`; the filename is used as given)
- `-m, --metadata`: Include filesystem metadata and, if optional dependencies are installed, embedded media tags
- `-t, --threads N`: Number of worker threads (default: `1`)
- `--magika`: Use Magika for file-type detection
- `--eta`: Estimate total processing time from a random sample instead of running a full scan
- `--no-progress`: Disable progress bars
- `--salt STRING`: Salt to prepend to file contents before hashing
- `--disable-hashing`: Skip computing file hashes

### Example Output

Running `lsd ~/media --metadata` produces records such as:

```json
{
  "relative_path": "song.mp3",
  "size": 5242880,
  "extension": "mp3",
  "hashes": {
    "md5": "...",
    "sha1": "...",
    "sha256": "..."
  },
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
    "fields": {
      "title": "Song Title",
      "artist": "Artist Name",
      "album": "Album Name",
      "track": 1,
      "track_total": 12,
      "date": "2024"
    },
    "duration_ms": 213045,
    "has_cover_art": true
  }
}
```

## Python Usage

```python
from lysergic import LSD

lsd = LSD("/path/to/directory", include_metadata=True, num_threads=4, use_magika=True)

# Iterate over file records
for file_info in lsd.process_directory():
    print(file_info)

# Or write JSON Lines to a file
lsd.process_and_save("output.jsonl.gz", compress=True)

# Estimate processing time
estimate = lsd.estimate_processing_time()
print(f"Estimated time: {LSD.format_time(estimate['total_estimated_time'])}")
```

## Project Structure

- `lysergic/lysergic.py`: Core `LSD` scanner class and `lsd` CLI entry point (`main`).
- `lysergic/extractors.py`: Pluggable media metadata extractor registry (`MutagenAudioExtractor`, `MediaInfoVideoExtractor`, `EpubExtractor`).
- `lysergic/test_lysergic.py`: Unit tests for `LSD`.

See `USAGE.md` for full CLI flags, output schema, Python API details, and troubleshooting.
