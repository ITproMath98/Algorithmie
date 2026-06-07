# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`Algorithmie` is a teaching collection of standalone Python algorithm exercises that accompany the French-language "Algorithmes en Python" YouTube series (foxxpy). Each numbered episode is a self-contained exercise — there is no shared library, package, build system, or dependency manifest. The repository is a flat set of ~165 episode directories at the root plus `README.md` (the index mapping each episode to its YouTube URL) and `Exercices d'algorithmie.ods` (a spreadsheet of exercises).

## Directory and file conventions

- Each exercise lives in a top-level directory named `NNN. <French description>` (e.g. `048. Fusionner deux dictionnaires`). The number matches the episode number in `README.md`. Note gaps exist (e.g. episode 031, "La tour de Hanoï", is listed in the README but has no directory).
- A directory contains one **solution module** (snake_case English name, e.g. `merge_dict.py`, `get_dividers.py`) defining the algorithm as one or more plain functions, and optionally a companion **demo script** prefixed `test_` (e.g. `test_merge_dict.py`).
- The `test_` files are **not** automated test suites: they contain no `assert`, no `pytest`, and no `unittest`. They import the solution function with a bare local import (`from merge_dict import merge_dict`), run a few hand-picked cases, and `print()` the results, calling the demo at module level so output appears on execution.
- Local imports mean scripts must be run **from inside the exercise directory**, not from the repo root.
- Some directories carry committed `__pycache__/` artifacts; ignore them.

## Running an exercise

There is no test runner, linter, or build step. To run a demo script, cd into its directory first so the local import resolves:

```bash
cd "048. Fusionner deux dictionnaires" && python test_merge_dict.py
```

To exercise a solution module that has no `test_` companion, run it interactively or call its functions yourself from that directory:

```bash
cd "001. Liste des diviseurs d'un nombre entier" && python -c "from get_dividers import get_dividers; print(get_dividers(12))"
```

## Code conventions to match when adding or editing exercises

- Solutions are pure functions returning a value (not printing); the demo script does the printing. Keep that separation.
- Docstrings are written in **French**, one line, describing what the function does. Function and variable names are typically **English** snake_case. Match this bilingual style.
- Code targets the standard library only — no third-party imports. The codebase predates a single Python version: some files assume Python 2 idioms (e.g. `151. Les piles/pile.py` uses `sys.maxint`) while cached bytecode shows 3.8/3.9. Prefer Python 3 for new or edited code, and don't assume a file runs under both.
- When an exercise demonstrates several approaches to the same problem, expose each as a separate function in the same module (e.g. `merge_dict` and `merge_dict_for`) and show all of them in the demo script.
- Keep each exercise fully self-contained — do not introduce cross-directory imports or a shared module.

## Adding a new exercise

1. Create a directory `NNN. <French description>` using the next episode number.
2. Add the solution module (English snake_case filename, French docstrings).
3. Optionally add a `test_<name>.py` demo following the print-based pattern above.
4. Add the corresponding `NNN/ <description> : <url>` line to `README.md`.
