# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This repository is the working directory for the "Claude Code for Non-Programmers" workshop
(instructor: Dr. Amornthep Thongchiw, Reinforce Business Intelligence). The main lab exercise
is a Python script that fetches stock prices using `yfinance`.

## Environment

- Python 3.13 via Anaconda environment `Py_313`.
- Key libraries: `yfinance`, `pandas`, `rich`, `matplotlib`.
- Editor: VS Code with the Claude Code extension.

## Common commands

Activate the correct environment before running or installing anything:

```
conda activate Py_313
```

Run a script:

```
python <script_name>.py
```

Install a missing library into the workshop environment:

```
conda activate Py_313
pip install <package_name>
```
