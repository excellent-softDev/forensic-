# FaceForensics++ Downloader

A command-line downloader for the FaceForensics++ v3 dataset release.

## Requirements

- Python 3
- `tqdm` (`py -m pip install tqdm` on Windows)

## Example

Download up to five entries from each available dataset using c23 compression:

```powershell
py download_ffpp.py "D:\datasets\ffpp" --dataset all --compression c23 --type videos --num_videos 5
```

Choose `raw`, `c23`, or `c40` with `--compression`. The `raw` option is the
release's raw/c0 video variant; it is not necessarily uncompressed video.
Use `py download_ffpp.py --help` to see the available dataset and server
options.

Review and comply with the dataset's terms of use and access requirements
before downloading. Dataset media is not included in this repository; keep
downloaded files local and do not redistribute them without authorization.
