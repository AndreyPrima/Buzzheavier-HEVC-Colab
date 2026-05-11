# BuzzHeavier & Torrent Video HEVC Re-encoder for Google Colab

A Jupyter notebook that automates batch-downloading video files from BuzzHeavier forks and BitTorrent (magnet/torrent), then re-encodes them to HEVC (H.265) using hardware-accelerated NVENC. The notebook runs entirely in Google Colab with a free GPU runtime.

## Features

- **Multi-source download** – Accepts BuzzHeavier file IDs, full URLs, or magnet links.
- **BitTorrent support** – Downloads via magnet links using aria2 with automatic video file selection.
- **Hardware encoding** – Uses NVIDIA NVENC (HEVC) when available, with automatic fallback to CPU (libx265) if the runtime lacks GPU support.
- **Intelligent encode skip** – If the source is already HEVC and no scaling is requested, the file is copied instead of re-encoded to preserve quality.
- **Remux-safe stream mapping** – Copies all audio tracks and subtitles untouched, avoiding re-encode of those streams.
- **Disk space verification** – Checks available free space before starting a download to prevent out-of-storage errors.
- **Robust network handling** – Uses session retries for HTTP downloads and uploads with exponential backoff.
- **Multi-site upload** – Optionally uploads the finished file to BuzzHeavier, bzzhr.co, and fuckingfast.net simultaneously.
- **Progress bars** – Download and upload progress are displayed with tqdm.

## Requirements

- A Google account to use [Google Colab](https://colab.research.google.com/).
- A Colab runtime with a GPU (select **Runtime → Change runtime type → GPU**). NVENC requires an NVIDIA GPU; if none is available, the notebook falls back to software encoding.
- (Optional) An account ID / API token for authenticated uploads. Leave the `ACCOUNT_ID` field empty for anonymous uploads.

## How to Use

1. Open the notebook directly in Colab using the badge below.
   
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github.com/AndreyPrima/Buzzheavier-HEVC-Colab/blob/main/main.ipynb)  

3. Modify the configuration in the **"Settings"** cell:
   - `INPUT_TARGETS` – List of file IDs, full URLs, or magnet links.
   - `DEFAULT_DOMAIN` – Domain used when only a file ID is given (e.g., `bzzhr.co`).
   - `UPLOAD_TO_ALL_SITES` – Set to `True` to upload to multiple hosts.
   - `CQ_VALUE`, `PRESET`, `TUNE` – NVENC quality parameters.
   - `VIDEO_SCALE` – Optional resolution scaling (e.g., `'1920:-2'`).
   - `ACCOUNT_ID` – API token for authenticated uploads.
   - `OUTPUT_PREFIX` – Prefix added to the compressed file name.

4. Run all cells (**Runtime → Run all**). The notebook will:
   - Install required system tools (aria2, ffmpeg with NVENC).
   - Download the source file(s).
   - Encode the video to HEVC while preserving audio/subtitles.
   - Upload the result to the selected host(s).
   - Clean up temporary files.

## Configuration Reference

| Variable | Description | Default |
|----------|-------------|---------|
| `INPUT_TARGETS` | List of URLs, 12-character file IDs, or magnet links | `['abc123def456', ...]` |
| `DEFAULT_DOMAIN` | Fallback domain when only an ID is provided | `'bzzhr.co'` |
| `UPLOAD_TO_ALL_SITES` | Upload to multiple sites simultaneously | `False` |
| `CQ_VALUE` | Constant Quality for NVENC (lower = better) | `28` |
| `PRESET` | Encoding preset (`p1` to `p7`) | `'p7'` |
| `TUNE` | NVENC tuning (`hq`, `ll`, `ull`) | `'hq'` |
| `VIDEO_SCALE` | Scale filter, e.g. `'1280:-2'` | `''` (off) |
| `ACCOUNT_ID` | API Bearer token for uploads | `''` (anonymous) |
| `OUTPUT_PREFIX` | Prefix added to output filename | `'hevc_'` |

## Output

- Re-encoded files are saved as Matroska (`.mkv`) containers to preserve all streams.
- The original audio and subtitle tracks are copied without alteration.
- Uploaded files receive a public link displayed in the output log.
- All temporary files are deleted after successful processing.

## Notes

- This notebook is intended for use with content you have the right to download and re-encode.
- Google Colab’s free GPU may limit session duration and available VRAM. Very large files may require a Colab Pro subscription.
- If NVENC is not detected (e.g., when using a CPU-only runtime), encoding falls back to `libx265` in medium preset with the same CQ value.
- The script uses persistent HTTP sessions with 5 retries on 5xx errors. Magnet downloads rely on aria2 with no seeding after completion.

## License

This project is provided as-is without warranty. You are responsible for complying with the terms of service of the platforms involved.
