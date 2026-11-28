# Smart Hospital ER Triage System (C++ DSA)

A console program in C++11 that manages an emergency room: patient intake, severity-based priority, ward beds, undo, and patient lookup.

**Author:** Aun Haider Niazi
**Program:** BS Information Engineering Technology, Foundation University Islamabad (FUSST)

## Features

- Waiting patients ordered by severity (10 = critical, 1 = minor), with arrival order as the tie-breaker
- Severity can be raised later if a patient's condition worsens
- Admit the highest-priority patient into a 5-bed ward, and free the bed on discharge
- Undo the last registration, admission, discharge or escalation
- Look up a patient by ID
- Save the patient log to `er_records.txt` on exit

## Data structures

| Structure | Used for | Time complexity |
| :--- | :--- | :--- |
| Max-heap (`priority_queue`) | Waiting patients by severity | O(log n) insert and extract |
| Doubly linked list (`WardNode`) | Active ward beds | O(1) insert and delete at a node |
| Stack (`undoStack`) | Undo history | O(1) push and pop |
| Hash map (`unordered_map`) | Patient lookup by ID | O(1) average lookup |

## Build and run

```bash
g++ -std=c++11 -Wall -Wextra er_triage.cpp -o er_triage
./er_triage
```

On Windows, run `er_triage.exe` after compiling.

## Author

Aun Haider Niazi, BS Information Engineering Technology, Foundation University Islamabad (FUSST)
