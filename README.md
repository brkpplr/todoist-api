# Todoist-Script

---

## Description

This script aims to automate task creation and scheduling for the [Todoist](https://todoist.com/) app.

## Building

The API modules use `requests`. Install it in your Python environment:

```powershell
python -m pip install requests
```

The CLI reads `.data/api_data.json` from the current working directory; it expects a JSON object with a `token` field. Keep that file and any task data local; `.data/` is ignored by Git.

## Running

Run the program from the repository root so it can find `.data/api_data.json`:

```powershell
python main.py -h
```

The tracked `.bin.sh` points to an obsolete checkout path. If you use a shell alias, point it at your current checkout instead.

## Current Capabilities

- Shifting the due time for the task of the day by however among you want +/-00:00
  - Example: ```shift +02:00``` will move all the task for the day by two hours in case you slept in.
- Spawn from one to multiple tasks in any project and section, with a due date attach to it.

## Future Features

- Generate SCRUM documents written in Markdown to be able to: 
  - Write out your personal todo for the day or week and load these tasks on the current Sprint project.
  - Import tasks, sections, and projects from Todoist into the Current Scrum document.
  - Synchronize the work that is in Todoist, and the SCRUM paper. (Markdown Sync)
