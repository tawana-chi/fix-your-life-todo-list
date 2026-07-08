# fix-your-life-todo-list

# To-Do List Manager

A simple command-line To-Do List app built in Python. Tasks are saved to a local JSON file, so your list persists between runs.

## Features

- View all tasks with their status (Pending / Completed)
- Add new tasks
- Mark tasks as complete
- Mark tasks as incomplete
- Delete tasks
- Tasks are automatically saved to `todo_list.json`

## Requirements

- Python 3.x (no external libraries needed)

## Usage

Clone the repo and run the script:

```bash
git clone https://github.com/tawana-chi/fix-your-life-todo-list.git
cd fix-your-life-todo-list
python project.py
```
Enter the number of the action you want, and follow the prompts.

## How it works

Tasks are stored as a list of dictionaries in `todo_list.json`, each with a `description` and a `complete` status:

```json
{
  "tasks": [
    {"description": "Buy milk", "complete": false},
    {"description": "Walk the dog", "complete": true}
  ]
}
```

The file is created automatically the first time you add a task — no setup required.

## Status

This project was built to practice intermediate Python concepts: file I/O, JSON handling, error handling, and basic CLI design. A web version is planned for the future.

## License

Feel free to use or modify this project for learning purposes.
