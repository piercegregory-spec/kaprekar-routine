# Kaprekar's Routine

A Jupyter notebook for exploring Kaprekar's routine in base 10, binary and hexadecimal.

## The routine

Take a number whose digits are not all the same. Arrange its digits largest-first and smallest-first, subtract the smaller from the larger, and keep the same number of digits (padding with leading zeros). Repeat on the difference.

For four digits, D. R. Kaprekar found (1949) that every start reaches **6174** in at most 7 steps, and 6174 maps to itself:

```
3524:  5432 - 2345 = 3087
       8730 - 0378 = 8352
       8532 - 2358 = 6174
       7641 - 1467 = 6174   ← stays there forever
```

## What the notebook does

1. **Try a four-digit number** and see its path to 6174.
2. **Check them all:** every eligible four-digit number reaches 6174, and none needs more than 7 steps.
3. **Other digit counts:** three digits have their own constant, 495. Five digits and beyond end in cycles instead of a single constant.
4. **Any number, any length (base 10):** type a number and watch the differences appear one at a time. The run stops as soon as a value repeats, and the repeating values (a fixed point or a cycle) are highlighted. Leading zeros count toward the width, so `0042` runs as four digits.
5. **Binary:** enter a base-10 number. It is converted to binary and the routine runs on its bits. Every start reaches a fixed point after one subtraction, because sorting the bits depends only on how many 1s and 0s there are, and the difference keeps the same counts.
6. **Hexadecimal:** enter a base-10 number (or hex with a `0x` prefix). It is converted to base 16 and the routine runs on its hex digits. Three hex digits have their own constant, `7F8` (= 2040), the base-16 counterpart of 495. Other widths end in cycles.

The interactive cells save each run to a text file named after the input number. The file's header names the number and the base and briefly describes the process:

| Cell | File name |
|---|---|
| Base 10 | `kaprekar_<number>.txt` |
| Binary | `kaprekar_binary_<number>.txt` |
| Hexadecimal | `kaprekar_hex_<number>.txt` |

The `.txt` files in this folder are example runs.

## Running it

Open `kaprekar_notebook.ipynb` in Jupyter, JupyterLab, VS Code or Google Colab and run the cells from the top. It needs only Python 3 and IPython, with no other packages. Set `DELAY = 0` in an interactive cell to see a run all at once instead of step by step.
