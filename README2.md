# Love Heart

A heart made entirely of the words "I love you" in 20 different languages, drawn with Python's `turtle` and `tkinter`.

The phrases drop in one by one until the heart is full, then random words keep shimmering softly.

## Requirements

- Python 3.8+
- No extra packages. `turtle` and `tkinter` come with most Python installs.

## Run

```bash
python loveyou.py
```

Close the window to quit.

## Languages

English, Turkish, Spanish, French, German, Italian, Portuguese, Russian, Korean, Japanese, Chinese, Hindi, Greek, Dutch, Swedish, Polish, Thai, Vietnamese, Indonesian, Ukrainian.

## Customize

Edit the constants at the top of `loveyou.py`:

| Constant | What it does |
|----------|--------------|
| `DURATION` | Seconds it takes to fill the heart (default: 10) |
| `SIZES` | Font sizes used for the words |
| `FONT` | Font family (default: Arial) |
| `BG` | Background colour |
| `SC` | Size of the heart |
| `PHRASES` | The list of phrases. Add your own language or name. |

To change the heart colours, edit `wine`, `crimson` and `blood` inside the `build()` function (RGB values from 0 to 1).

## Note

Some languages (Hindi, Thai, Korean, Japanese, Chinese) need a font that supports them. If you see empty boxes, change `FONT` to one installed on your system, such as `"Segoe UI"` on Windows.
