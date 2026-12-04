# Python Task Manager

Educational Python class for managing tasks with JSON persistence.

## Implementation

`main.py` defines `GerenciadorTarefas`, supporting task creation, listing by completion status, marking complete, deletion and priority filtering. Records contain description, deadline, priority and completion status.

## Usage

Import `GerenciadorTarefas` from `main` in Python 3 and instantiate it with a local JSON path. The file is created on saving. The module defines a class rather than an interactive CLI.

## Limitations

Dates and priorities are not validated; malformed JSON and concurrent writes need handling. Use test data and avoid committing personal task files.
