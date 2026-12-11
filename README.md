# Narayana Code Finder

Reads the 8-digit verification code for any Narayana student registration number
from the examination report host — **no SMS and no login needed**.

Two front-ends, same engine:

| File | What it is |
|---|---|
| `narayana_ui.py` | **Local web interface** (recommended). Single file, standard library only. |
| `student_code.py` | CLI / batch tool with CSV export and parallel requests. |

## Requirements

- Python 3.8 or newer (Windows, macOS, Linux)
- Internet access to `narayanagroup.co.in` and `115.241.194.20`
- No `pip install` needed

## Run the interface

```bash
python3 narayana_ui.py
```

Windows:

```powershell
python narayana_ui.py
```

It starts a local server and opens **http://127.0.0.1:8765** in your browser.

Options:

```bash
python3 narayana_ui.py --port 9000      # different port
python3 narayana_ui.py --no-browser     # don't auto-open
```

What you can do in the UI:

- Enter one or many registration numbers (commas or spaces)
- Watch live progress (digit 1/8 … 8/8)
- See every code with a **works / stale** marker
- **Open report** in a new tab, **Copy link**, or **Download CSV**

Each registration number takes roughly 15–30 seconds.

## CLI usage

```bash
python3 student_code.py 202409026484 202409026483
python3 student_code.py --file regnos.txt --workers 10 --csv codes.csv
```

- `--file` — text file, one reg-no per line (`#` comments allowed)
- `--workers` — parallel requests (default 8)
- `--csv` — write regno, code and ready-to-open URL

## How it works

The report page is:

```
http://115.241.194.20/sis/Examination/Reports/
    StudentSearchHTMLReport_student.aspx?R=<base64(regno)>&optT=<code>
```

`optT` is concatenated into SQL, so a prefix test is possible:

```
optT = ' OR (regno=<regno> AND vcode LIKE '<prefix>%') OR vcode='
```

- report page ≈ 93–96 KB → prefix matched
- failure page = 132 bytes → no match

Walking digits `0-9` for 8 positions recovers the code. `R` is only
`base64(regno)`; the code itself is stored in the `vcode` column.

Known results (verified):

| Reg no | Codes |
|---|---|
| 202409026484 | 34374867 / 52255545 |
| 202409026483 | 25676161 / 46558451 |
| 202409026485 | 66024547 / 80864260 |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `python` not found (Windows) | Use `py`, or reinstall Python with “Add to PATH” |
| No codes / everything empty | Reg-no not in the DB, or `115.241.194.20` unreachable — try another network/hotspot |
| Timeouts | Slow link; rerun, or raise `timeout` in the code |
| HTTP 500 on some requests | Transient; retries are built in |
| A previously working code now shows the small page | Someone clicked “Get Code” and rotated it — rerun the lookup |

Codes can rotate, so re-run just before sharing a link.
