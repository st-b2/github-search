# 🔎 GitHub Search

Two versions of a CLI utility for searching GitHub repositories via the official API.

## 📦 Files

| File | Description |
|---|---|
| `github_search_N_args.py` | Interactive version. Prompts for input via `input()`. |
| `github_search_args.py` | Version with CLI flags (`argparse`). Convenient for scripts and automation. |

## ⚙ Requirements

- Python 3.11+
- requests

## 🚀 Installation

```bash
pip install requests
```
## 🌟 Usage

1. Interactive version (..._N_args)

```bash

python github_search_N_args.py
```
The script will ask:
```text
What are you looking for: cybersec
How many results do you want to see: 5
```
Sorting is always by stars, the number of results is validated as a positive integer.

2. Version with arguments (..._args)

```bash

python github_search_args.py cybersec
python github_search_args.py "web scraper" -n 10 -l python -s stars
```
## 📑 Arguments of github_search_args.py
		
| Flag | Description | Default |
|---|---|---|
| query |	Search query (required) |	— |
| -n, --num	| How many results to show | 5 |
| -s, --sort	| Sorting: stars, forks, updated, help-wanted-issues | stars |
| -l, --language | Filter by language (e.g. python) |	— |

Help:
```bash

python github_search_args.py --help
```
## 💡 Example output
```text

Found repositories: 12345

torvalds/linux — 180000 ⭐
URL: https://github.com/torvalds/linux
```
