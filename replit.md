# C Lists and Stacks Lab

## Overview
This is a C programming lab focused on implementing operations for linked lists (ArrayList) and stacks. Students complete exercises in `exercises.c`.

## Project Structure
- `exercises.c` — Student implementation file (the only file students should modify)
- `arraylist.h` / `arraylist.c` — ArrayList (linked list) TDA implementation
- `stack.h` — Stack TDA header
- `test.c` — Test suite
- `test.sh` — Build and test runner script
- `log` — Tracks test results over time

## Running Tests
Open the Shell and run:
```bash
bash test.sh
```

This compiles `test.c` with gcc and runs the test suite, showing pass/fail results for each exercise.

## Workflow
- **Start application**: Runs `bash test.sh` (console output)

## Language & Tools
- Language: C (GCC 14.3.0)
- Build: gcc with `-Wall -Werror` flags
- No frontend, no backend server — pure C console application
