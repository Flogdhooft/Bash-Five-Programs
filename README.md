# Bash-Five-Programs

A collection of five interactive Bash scripts built for the **Learn Bash Scripting by Building Five Programs** module from the freeCodeCamp Relational Databases curriculum.

## Programs Overview

| Script | Description | Key Bash Concepts |
| :--- | :--- | :--- |
| `questionnaire.sh` | Prompts the user with three questions and prints a personalized summary. | Variables, `read`, `echo -e` |
| `countdown.sh` | Counts down to zero from a positive integer passed as a CLI argument. | Positional arguments (`$1`), `if/else`, `while` loop, `(( ))`, `sleep` |
| `bingo.sh` | Generates a random Bingo call (`B`, `I`, `N`, `G`, `O`) between 1 and 75. | `$RANDOM`, modulo (`%`), `if / elif / else`, `(( ))` vs `[[ ]]` |
| `fortune.sh` | Magic 8-Ball style fortune teller that validates questions ending with `?`. | Indexed arrays, functions (`GET_FORTUNE`), `until` loop, regex (`=~`) |
| `five.sh` | Master script that executes all four programs sequentially. | Script orchestration, executable permissions |

## Usage

Make sure all scripts have execution permissions, then run the main script or any individual program:

```bash
chmod +x questionnaire.sh countdown.sh bingo.sh fortune.sh five.sh
./five.sh
```
