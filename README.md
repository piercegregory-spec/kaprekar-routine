# Kaprekar's Routine

Why do four decimal digits lead to **6174**, while two digits can keep cycling through five values? Explore the pattern in decimal, binary and hexadecimal.

## Watch, read or try it

- **[Download the narrated video (MP4, 3 min 58 sec, 19.7 MB)](https://github.com/piercegregory-spec/kaprekar-routine/raw/refs/heads/main/media/kaprekar-routine.mp4)**. Michael, an American English AI voice, guides you through animated subtractions and repeating cycles from two to twelve digits. The explanations stay on screen, with quiet instrumental music under the narration. Use the 21 chapter markers to jump to a digit length or number base.
- **[Read the historical notes and worked calculations](docs/kaprekar.md)**. Learn how D. R. Kaprekar presented his puzzle, then expand any of the 24 examples to see every subtraction up to the first repeat. You can also [download the offline HTML edition](https://github.com/piercegregory-spec/kaprekar-routine/raw/refs/heads/main/docs/kaprekar.html).
- **[Open the Jupyter notebook](kaprekar_notebook.ipynb)** to test your own numbers. See [Running it](#running-it) for instructions.

## The routine

Take a number whose digits are not all the same. Arrange its digits largest-first and smallest-first, subtract the smaller from the larger, and keep the same number of digits (padding with leading zeros). Repeat on the difference.

In 1949, D. R. Kaprekar announced that every four-digit decimal start with at least two distinct digits reaches **6174** in at most seven steps. Once there, the next subtraction gives 6174 again.

```
3524:  5432 - 2345 = 3087
       8730 - 0378 = 8352
       8532 - 2358 = 6174
       7641 - 1467 = 6174   ← stays there forever
```

## What the notebook does

1. **Try a four-digit number** and see its path to 6174.
2. **Check them all:** every eligible four-digit number reaches 6174, and none needs more than 7 steps.
3. **Other digit counts:** three digits have their own constant, 495. Five digits give three nonzero cycles. At six digits, both fixed points and longer cycles occur.
4. **Any number, any length (base 10):** type a number and watch the differences appear one at a time. The run stops as soon as a value repeats, and the repeating values (a fixed point or a cycle) are highlighted. Leading zeros count toward the width, so `0042` runs as four digits.
5. **Binary:** enter a base-10 number. It is converted to binary and the routine runs on its bits. One subtraction suffices to reach a fixed point. For mixed bits, the counts of 1s and 0s either stay the same or swap, giving the same difference on the next step.
6. **Hexadecimal:** enter a base-10 number (or hex with a `0x` prefix). It is converted to base 16 and the routine runs on its hex digits. Three hex digits have their own constant, `7F8` (= 2040), the base-16 counterpart of 495. Other widths can produce longer cycles.

### The exhaustive census (`kaprekar_notebook_exhaustive.ipynb`)

`kaprekar_notebook_exhaustive.ipynb` is the same notebook with one extra section, placed after the digit-count sampling. Instead of sampling, it finds **exactly** what share of all starts ends at each constant or cycle, for every width from 2 to 10 digits.

The routine depends only on which digits a number has, not their order, so it is enough to run one number for each set of digits and weight the result by how many numbers share that set. At 10 digits that is 92,378 runs instead of ten billion. Cycles are written starting from their smallest member, so the same loop is not counted twice. The whole census takes about 10 seconds. The 5- and 6-digit results were checked against a run of every single number.

| Digits | Eligible starts | Endings (share of starts) |
|---|---:|---|
| 2 | 90 | 5-cycle 09 → 81 → 63 → 27 → 45 (100%) |
| 3 | 990 | constant **495** (100%) |
| 4 | 9,990 | constant **6174** (100%) |
| 5 | 99,990 | 4-cycle from 61974 (48.48%), 4-cycle from 62964 (48.32%), 2-cycle from 53955 (3.19%) |
| 6 | 999,990 | 7-cycle from 420876 (93.55%), constant 631764 (6.25%), constant 549945 (0.20%) |
| 7 | 9,999,990 | 8-cycle from 7509843 (100%) |
| 8 | 99,999,990 | 7-cycle from 43208766 (48.78%), 3-cycle from 64308654 (48.25%), constant 97508421 (2.37%), constant 63317664 (0.60%) |
| 9 | 999,999,990 | 14-cycle from 753098643 (94.86%), constant 864197532 (5.14%), constant 554999445 (0.0034%) |
| 10 | 9,999,999,990 | 3-cycle from 6433086654 (39.25%), 7-cycle from 4332087666 (24.77%), 3-cycle from 6431088654 (12.91%), 3-cycle from 6543086544 (10.58%), constant 9753086421 (6.44%), 3-cycle from 9751088421 (5.58%), constant 9975084201 (0.41%), constant 6333176664 (0.043%) |

The interactive cells save each run to a text file named after the input number. The file's header names the number and the base and briefly describes the process:

| Cell | File name |
|---|---|
| Base 10 | `kaprekar_<number>.txt` |
| Binary | `kaprekar_binary_<number>.txt` |
| Hexadecimal | `kaprekar_hex_<number>.txt` |

The `.txt` files in this folder are example runs.

## Running it

Open `kaprekar_notebook.ipynb` in Jupyter, JupyterLab, VS Code or Google Colab and run the cells from the top. It needs only Python 3 and IPython, with no other packages. Set `DELAY = 0` in an interactive cell to see a run all at once instead of step by step.
