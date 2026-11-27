# Factory Equipment Preventive Maintenance Tracker

A command-line application written in C that helps a factory workshop plan preventive maintenance. It stores equipment and service records, calculates when each machine is next due, decides a maintenance status automatically, and produces maintenance reports. Unit tests use Google Test and the project builds with a Makefile.

**Engineering domain:** Manufacturing (equipment maintenance)

## Student Information

| Field | Details |
|---|---|
| Name | Janak Sharad Rahudkar |
| Roll number | 612509021 |
| Division / batch | 1 |
| GitHub repository | https://github.com/janakrahudkar008-hash/factory-maintenance-tracker |

## Problem Statement

In manufacturing workshops, maintenance supervisors track service schedules for many machines on paper or in spreadsheets. This leads to missed services, unexpected breakdowns, inconsistent records (duplicate IDs, impossible dates) and slow report preparation.

## Proposed Solution

A menu-driven program that keeps validated equipment and service records in text files. For every machine it calculates the next service date and the days remaining, then classifies the machine as `OK`, `DUE SOON`, `OVERDUE` or `UNDER REPAIR`. Supervisors can sort, filter and report on the whole fleet so that servicing can be planned before breakdowns happen.

## Features

- Add, view, search, update and delete equipment records
- Log service events (updates the last service date and clears the repair flag)
- Automatic next-service date, days remaining and status for every machine
- Sort by next due date; filter by status
- Reports: maintenance due (next N days), overdue equipment, fleet health summary, service history with total cost and average interval
- Input validation and error messages for invalid entries
- Data is loaded at startup and modified records are saved on exit; temporary files are used during saving
- Type `q` at supported input prompts to cancel the current operation

## Functional Requirements Summary

The full list (FR-01 to FR-20) is in [`docs/project_proposal.md`](docs/project_proposal.md). In short: record management (FR-01 to FR-08), service logging (FR-09), calculations and status decisions (FR-10 to FR-14), reports (FR-15 to FR-17), file storage (FR-18, FR-19) and input handling (FR-20). The mapping from requirements to modules and tests is in [`docs/detailed_design.md`](docs/detailed_design.md).

| Requirement | Behaviour |
|---|---|
| FR-01–FR-04 | Add equipment; validate IDs, reject duplicates, validate dates, intervals and hours. |
| FR-05–FR-08 | Search by ID, list, update and delete equipment. |
| FR-09 | Record services and update the last service date. |
| FR-10–FR-12 | Calculate next service date, days remaining and maintenance status. |
| FR-13–FR-14 | Sort by due date and filter by status. |
| FR-15–FR-17 | Produce due, overdue and fleet health reports. |
| FR-18–FR-19 | Load and save records and report file errors. |
| FR-20 | Reject invalid input and unsupported menu choices. |

## Software Architecture

![Software Architecture](docs/architecture.png)

`main.c` controls the workflow and calls the modules. Lower layers never call upper layers. All functions that can fail return a `Status_t` code; `main.c` and `report.c` turn codes into messages.

### Maintenance decision logic

- Next due date = last service date + service interval (days).
- Days remaining = next due date − current local date.
- `UNDER REPAIR`: repair flag is set (takes priority).
- `OVERDUE`: days remaining is negative.
- `DUE SOON`: 0–7 days remaining, inclusive.
- `OK`: more than 7 days remaining.
- Average service interval = (latest service date − earliest service date) / (number of services − 1), when at least two services exist.

## Module Descriptions

| Module | Files | Responsibility |
|---|---|---|
| Common definitions | `include/common.h` | Status codes and project-wide constants |
| Date utilities | `date_utils.c/.h` | Leap years, days in month, adding days, comparing dates, today's date |
| Validation | `validation.c/.h` | Validate IDs, dates, numbers, text and menu choices; strict text parsing |
| Equipment management | `equipment.c/.h` | Equipment and service-log data model; add, find, update, delete; log a service |
| Maintenance logic | `maintenance.c/.h` | Next due date, days remaining, status, sorting, filtering, statistics |
| File handling | `file_handler.c/.h` | Save and load text files with full error checking |
| Reports | `report.c/.h` | Tables, reports and user-facing messages |
| Main application | `main.c` | Menu, input prompts, workflow, load on start, save on exit |

## Folder Structure

```
factory-maintenance-tracker/
|-- src/
|   |-- main.c
|   |-- date_utils.c
|   |-- validation.c
|   |-- equipment.c
|   |-- maintenance.c
|   |-- file_handler.c
|   `-- report.c
|-- include/
|   |-- common.h
|   |-- date_utils.h
|   |-- validation.h
|   |-- equipment.h
|   |-- maintenance.h
|   |-- file_handler.h
|   `-- report.h
|-- tests/
|   |-- test_date_utils.cpp
|   |-- test_validation.cpp
|   |-- test_equipment.cpp
|   |-- test_maintenance.cpp
|   |-- test_file_handler.cpp
|   `-- test_report.cpp
|-- data/
|   |-- equipment.txt
|   `-- service_log.txt
|-- docs/
|   |-- project_proposal.md
|   |-- detailed_design.md
|   |-- README.md
|   `-- architecture.png
|-- Makefile
|-- README.md
|-- .gitignore
`-- LICENSE
```

## C Concepts Used

| Concept | Where and why |
|---|---|
| Functions | One responsibility each, clear parameters, `Status_t` return values |
| Structures | `Equipment_t`, `ServiceRecord_t`, `Date_t`, `EquipmentList_t`, `ServiceLog_t`, `FleetSummary_t` |
| Enumerations | `Status_t`, `MaintenanceStatus_t`, `EquipmentType_t` |
| Arrays and strings | Fixed-size record collections; bounded text fields |
| Pointers | Passing structures to functions, output parameters, `const` for read-only input |
| Constants | `#define` constants in `common.h` instead of magic numbers |
| File handling | `fopen`, `fgets`, `fprintf`, `fclose`, `rename`, each result checked |
| Error and status codes | Status codes communicate errors to callers |
| Header guards and `extern "C"` | Allow the C++ test files to link to the C modules |

## Coding Standards Followed

- Four-space indentation, no tabs; Allman brace style; one statement per line
- `snake_case` file names, `camelCase` functions and variables, `PascalCase_t` types, `UPPER_SNAKE_CASE` constants
- C sources use `-std=c11 -Wall -Wextra -Wpedantic`; a clean build was verified without warnings
- Public functions use pointer checks and input validation where applicable
- No global variables, no dynamic memory, no unsafe input functions (`gets`, `scanf` on strings)
- Comments explain purpose, parameters and return values, not the obvious

## Prerequisites

You need `gcc`, `g++`, `make` and Google Test.

**Windows (MSYS2).** Open the **MSYS2 UCRT64** terminal and run:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gtest make git
```

**Ubuntu / Debian:**

```bash
sudo apt install build-essential libgtest-dev git
```

**macOS (Homebrew):**

```bash
brew install gcc googletest
# Ensure gcc, g++, make and the Google Test headers/libraries are on your build paths.
```

## Build Instructions

Run all commands from the repository root (the folder that contains the `Makefile`).

```bash
git clone https://github.com/janakrahudkar008-hash/factory-maintenance-tracker.git
cd factory-maintenance-tracker
make all
```

If using the supplied ZIP instead of Git, extract it, open the project root and run `make clean` before `make all` to remove platform-specific build artifacts. `mkdir -p data` recreates the data directory if necessary.

This compiles each source file separately into `build/` and links `build/maintenance_tracker` (or `build/maintenance_tracker.exe` on Windows).

## Run Instructions

```bash
make run
```

The program reads `data/equipment.txt` and `data/service_log.txt` (paths are relative, so always start it from the repository root). Choose `0` to save and exit. If the data files are missing the program starts empty; the `data` folder must exist for saving to work.

## Test Instructions

```bash
make test
```

This builds the Google Test executable and runs every test. The test executable is `build/run_tests` (or `build/run_tests.exe` on Windows). A successful run should report zero failed tests. `make clean` removes the `build/` folder. If `gtest/gtest.h` is missing, install Google Test for the same compiler/toolchain used by the Makefile.

## Sample Input

`data/equipment.txt` (fields: `ID|Name|Type|Location|InstallDate|IntervalDays|LastServiceDate|RunningHours|UnderRepair`):

```
EQ-0001|CNC Lathe A|0|Shop Floor 1|15-03-2022|90|01-10-2026|4520.5|0
EQ-0002|Air Compressor|3|Utility Room|01-06-2021|30|15-10-2026|9800.0|0
EQ-0003|Drill Press B|1|Shop Floor 2|10-09-2020|60|01-08-2026|7300.0|0
```

Equipment types: `0` Lathe, `1` Drill, `2` Mill, `3` Compressor, `4` Conveyor, `5` Generator, `6` Other. Dates use `DD-MM-YYYY`.

`data/service_log.txt` (fields: `ID|ServiceDate|Technician|Cost|Remarks`):

```text
EQ-0001|01-07-2026|R. Patil|2400.00|Oil change and belt check
EQ-0001|01-10-2026|R. Patil|2500.00|Spindle lubrication
```

To reproduce the fleet summary using the supplied data, run `make run`, enter `9`, then `3`, then `0` to return to the main menu and `0` to exit.

## Sample Output

The statuses depend on the system date. The following illustrative output uses 11-11-2026 as the reference date and the shipped sample data. Actual statuses vary with the system date.

**Main menu**

```
=== Factory Equipment Preventive Maintenance Tracker ===
Today: 11-11-2026
1. Add equipment
2. View all equipment
3. Search by ID
4. Update equipment
5. Delete equipment
6. Log service event
7. Sort by next due date
8. Filter by status
9. Reports
0. Save and exit
Enter choice:
```

**Option 7: sorted by next due date**

```
ID       Name                     Last Service Next Due    Days Left  Status
--------------------------------------------------------------------------------
EQ-0003  Drill Press B            01-08-2026   30-09-2026        -42  OVERDUE
EQ-0007  Hydraulic Press          01-10-2026   31-10-2026        -11  UNDER REPAIR
EQ-0005  Belt Conveyor 1          20-09-2026   04-11-2026         -7  OVERDUE
EQ-0008  CNC Lathe B              14-08-2026   12-11-2026          1  DUE SOON
EQ-0002  Air Compressor           15-10-2026   14-11-2026          3  DUE SOON
EQ-0001  CNC Lathe A              01-10-2026   30-12-2026         49  OK
EQ-0004  Milling Machine          05-09-2026   03-01-2027         53  OK
EQ-0006  Diesel Generator         10-07-2026   06-01-2027         56  OK
--------------------------------------------------------------------------------
Machines listed: 8
```

**Reports, option 3: fleet health summary**

```
FLEET HEALTH SUMMARY
--------------------------------------------------------------------------------
Total equipment : 8
OK              : 3 (37.5%)
Due soon        : 2 (25.0%)
Overdue         : 2 (25.0%)
Under repair    : 1 (12.5%)
```

**Reports, option 4: service history of EQ-0001**

```
SERVICE HISTORY FOR EQ-0001
--------------------------------------------------------------------------------
Date        Technician                   Cost  Remarks
--------------------------------------------------------------------------------
01-07-2026  R. Patil                  2400.00  Oil change and belt check
01-10-2026  R. Patil                  2500.00  Spindle lubrication
--------------------------------------------------------------------------------
Services recorded : 2
Total cost        : 4900.00
Average interval  : 92.0 days
```

**Invalid input is rejected without crashing**

```
Enter choice: abc
Invalid choice, enter a number from 0 to 9.
Equipment ID (for example EQ-0001): EQ-0001
Equipment ID already exists.
Installation date (DD-MM-YYYY): 01-01-2030
The date cannot be in the future.
```

## Unit-Testing Summary

Google Test covers every module through the C++ files in `tests/`. The six test files contain 279 Google Test case definitions. The tests are designed to cover positive, negative and boundary cases. Run `make test` to verify execution and results. A fresh C build and menu/report execution were verified; test execution could not be verified in the review environment because the Google Test headers were not installed.

| Test file | Module | Main areas |
|---|---|---|
| `test_date_utils.cpp` (38) | date_utils | Leap years, month lengths, adding days across month, year and leap boundaries, comparison, formatting |
| `test_validation.cpp` (59) | validation | IDs, dates, numeric ranges and boundaries, text fields, strict parsing |
| `test_equipment.cpp` (54) | equipment | Add, duplicate, capacity limit, find, update, delete, service logging, data unchanged after errors |
| `test_maintenance.cpp` (50) | maintenance | Next due, days remaining, status boundaries (7, 0, -1 days), sorting, filtering, fleet summary, average interval |
| `test_file_handler.cpp` (42) | file_handler | Round trip save and load, missing and empty files, malformed lines, duplicates |
| `test_report.cpp` (36) | report | Report content, ordering, window boundaries, empty data, status messages |

The suite includes normal operations, invalid inputs and boundary values, as well as temporary-file tests.

## Error-Handling Summary

- Fallible module operations generally return a `Status_t` code
- Null pointers, invalid arguments and corrupt counts are checked where applicable
- Duplicate IDs, missing records, empty collections and full storage have their own codes
- Data-changing functions are all-or-nothing: after an error the data is unchanged
- Keyboard input is read with `fgets`; over-long lines are discarded and the user is asked again
- Files: a missing file at startup means an empty start; malformed lines are skipped, counted and reported; saving writes a temporary file first and attempts to rename it; if saving fails on exit the user may retry

## Known Limitations

- Maximum 100 equipment records and 500 service-log entries (fixed arrays)
- Single user, command-line interface, English only
- Statuses depend on the computer's system date
- Dates must use `DD-MM-YYYY`, years 2000 to 2100
- The `|` character cannot be used inside text fields
- Updating a record asks for all fields again
- Reports are shown on screen only
- Must be started from the repository root so that the `data/` paths resolve
- The two data files are saved separately; saving is not a single atomic transaction. The replacement fallback can remove the original file before a second rename attempt, so back up important data.
- Changes are saved on normal exit, not continuously; unexpected termination can lose unsaved changes.

## Future Enhancements

- Save reports to a file and export to CSV
- Edit a single field instead of re-entering the whole record
- Search by name or location
- Dynamic memory so the record limits disappear
- Maintenance reminders by email or message
- Running-hours-based servicing in addition to date-based servicing

## Project Documentation and Reference

- [Project proposal](docs/project_proposal.md)
- [Detailed software design](docs/detailed_design.md)
- [Architecture diagram](docs/architecture.png)
- [Course mini-project guidelines](https://kapexlab.github.io/programming-fundamentals-and-software-engineering/)
- [License](LICENSE)

## GitHub Repository

https://github.com/janakrahudkar008-hash/factory-maintenance-tracker
