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

## Prerequisites

- A **Bash** environment :
  - **Linux / macOS :** Available natively in your default terminal.
  - **Windows :** Use **WSL (Ubuntu)** or **Git Bash** (included with Git for Windows). Native `cmd.exe` and PowerShell do not execute `.sh` scripts directly.
- **Git** installed to clone the repository.

## Installation

1. **Clone the repository and navigate into the project folder :**
   ```bash
   git clone https://github.com/Flogdhooft/Bash-Five-Programs.git
   cd Bash-Five-Programs
   ```
2. **Grant execution permissions to the scripts :**
   ```bash
   chmod +x *.sh
   ```
3. **Run all four programs sequentially via the master script :**
   ```bash
   ./five.sh
   ```
