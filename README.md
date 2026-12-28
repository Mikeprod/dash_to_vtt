# Dash to VTT
[![python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue)](https://docs.python.org/3.9/whatsnew)
[![linter and formatter: ruff](https://img.shields.io/badge/linter%20%26%20formatter-ruff-261230)](https://docs.astral.sh/ruff/)

Have you ever had a streaming video with subtitles you cannot retrieve? Those subtitles are usually in DASH format.

Dash to VTT is a simple Python tool that converts DASH subtitles to human and video players readable VTT format.

## Requirements
- Python 3.9 or later
- [uv](https://docs.astral.sh/uv/)

# Install
````shell
uv sync
````
`uv sync` creates a virtual environment and installs the project with its dev and test dependencies.

# Commands
All the tools are accessible via uv with a single command
````shell
uv run dashvtt --help
````

`dashvtt` groups two subcommands:

| Subcommand   | Purpose                                               |
|--------------|-------------------------------------------------------|
| `download`   | Download the DASH segments of a subtitle stream       |
| `create-vtt` | Build a VTT file from a folder of downloaded segments |

Verbosity flags go before the subcommand: `-v` for info logs, `-vv` for debug logs.

## Download the segments
````shell
uv run dashvtt download -u "https://example.com/.../subs-0.dash" -o dash
````
- `--url`, `-u`: URL of the first DASH file. It must end with `-0.dash`. Prompted if omitted.
- `--output`, `-o`: destination folder. Defaults to `dash`. Prompted if omitted.
- `--step`: segment step, defaults to `10000`.

## Create the VTT file
````shell
uv run dashvtt create-vtt -i dash -o subtitles.vtt
````
- `--input`, `-i`: folder with the downloaded segments. Defaults to `dash`.
- `--output`, `-o`: output file. Prompted if omitted. A `.vtt` extension is added when none is given, and a warning is shown for any other extension.

## Direct scripts
The two commands are also installed as standalone scripts:
````shell
uv run dash_dl --help
uv run dash_convert --help
````

# Development
````shell
uv run pytest
uv run ruff check
uv run ruff format
````
