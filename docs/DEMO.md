# Demo Guide --- Factory Equipment Preventive Maintenance Tracker

## 1. Project overview

The Factory Equipment Preventive Maintenance Tracker is a menu-driven
command-line application written in C. It helps a workshop keep
equipment records, record service events, calculate upcoming service
dates, classify maintenance status, and view maintenance reports.

The application uses text files for persistent storage: -
`data/equipment.txt` --- equipment master records. -
`data/service_log.txt` --- service history records.

The application uses the computer's system date when calculating
maintenance status. Therefore, days remaining and status labels will
change over time.

## 2. Requirements

Install the following tools before building the project:

-   GCC (C compiler)
-   G++ (C++ compiler, used to build the tests)
-   GNU Make
-   GoogleTest / Google Test development package

The Makefile compiles the application as C11 with
`-Wall -Wextra -Wpedantic`. The test files are C++17 and link against
GoogleTest.

### Install dependencies

**Ubuntu / Debian**

``` bash
sudo apt update
sudo apt install build-essential libgtest-dev
```

**Windows (MSYS2 UCRT64)**

``` bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gtest make
```

**macOS (Homebrew)**

``` bash
brew install gcc googletest
```

## 3. Build and launch

Open a terminal in the repository root (the directory containing
`Makefile`) and run:

``` bash
make clean
make all
```

The executable is created at: - Linux/macOS:
`build/maintenance_tracker` - Windows: `build/maintenance_tracker.exe`

Launch the program with:

``` bash
make run
```

Run it from the repository root. The data-file paths are relative to
that directory. The `data/` directory must exist when saving.

At startup, the program attempts to load both data files. If a data file
is missing, the application can start with an empty collection. The
shipped repository includes sample data for eight equipment records and
service history.

## 4. Main menu demonstration

The main menu contains these options:

    Option Operation
  -------- ------------------------------
         1 Add equipment
         2 View all equipment
         3 Search by ID
         4 Update equipment
         5 Delete equipment
         6 Log service event
         7 Sort by next due date
         8 Filter by maintenance status
         9 Open reports
         0 Save and exit

A useful demonstration sequence is below. It starts with viewing the
existing sample records, so it does not modify the sample data.

### Step A --- View all equipment

Enter `2`.

The program displays the equipment table. Each row includes the
equipment ID, name, last service date, next due date, days remaining,
and maintenance status.

The sample equipment file contains eight records, including CNC lathes,
an air compressor, a drill press, a milling machine, a conveyor, a
generator, and a hydraulic press.

### Step B --- Sort by next service date

Enter `7`.

The program displays the equipment sorted by next due date, helping a
maintenance supervisor identify which machines need attention first.

### Step C --- Filter by status

Enter `8`. The status choices are:

    Number Status
  -------- --------------
         0 OK
         1 DUE SOON
         2 OVERDUE
         3 UNDER REPAIR

Enter one of the numbers to display only equipment with that status.

### Step D --- Open the reports menu

Enter `9` to open the reports submenu.

    Reports option What it displays
  ---------------- --------------------------------------------------
                 1 Maintenance due within a selected number of days
                 2 Overdue equipment
                 3 Fleet health summary
                 4 Service history for one equipment ID
                 0 Return to main menu

For a quick demonstration: 1. Enter `3` to display the fleet health
summary. 2. Return to the reports menu and enter `4`. 3. At the
equipment ID prompt, enter `EQ-0001` to display the service history for
the sample CNC Lathe A.

The service history report includes service dates, technicians, costs,
remarks, number of service events, total cost, and average interval
where available.

### Step E --- Search for an equipment record

Return to the main menu and enter `3`. Enter `EQ-0001`.

The program finds the matching equipment ID and displays its details.
Entering an ID that does not exist produces a not-found message.

## 5. Demonstrating record updates

The following operations modify the data files when the application
exits. To preserve the original sample data, make a backup of
`data/equipment.txt` and `data/service_log.txt` before demonstrating
these operations, or restore the files from Git afterward.

### Add equipment --- option 1

The program asks for: 1. A unique equipment ID in the format `EQ-`
followed by four digits (example: `EQ-0009`). 2. Equipment name. 3.
Equipment type (0 Lathe, 1 Drill, 2 Mill, 3 Compressor, 4 Conveyor, 5
Generator, 6 Other). 4. Location. 5. Installation date in `DD-MM-YYYY`
format. 6. Service interval in days (1--365). 7. Last service date in
`DD-MM-YYYY` format. 8. Running hours (0--500000). 9. Whether the
equipment is under repair (0 = no, 1 = yes).

Dates must be valid, cannot be in the future, and the last service date
cannot be before the installation date. Text fields cannot contain the
`|` delimiter.

### Log a service event --- option 6

Enter an existing equipment ID, then provide: - Service date
(`DD-MM-YYYY`) - Technician - Cost - Remarks (may be empty)

On success, the service record is added to the service log, the
equipment's last service date is updated when the new service date is
later, and the under-repair flag is cleared. The program also displays
the next service date.

### Update or delete equipment --- options 4 and 5

Option 4 asks for an existing ID and then collects the equipment fields
again. Option 5 asks for an existing ID and confirmation before deleting
the equipment record. The service history is retained when equipment is
deleted.

## 6. Maintenance calculation

The next service date is calculated as:

``` text
Next service date = Last service date + Service interval (days)
```

The number of days remaining is:

``` text
Days remaining = Next service date - Today's date
```

Status classification follows these rules: - `UNDER REPAIR` if the
repair flag is set; this takes priority over date-based status. -
`OVERDUE` if the next service date has passed (days remaining is
negative). - `DUE SOON` if service is due today or within the next 7
days. - `OK` if more than 7 days remain.

The date utility module handles calendar boundaries and leap years.

## 7. Input validation demonstration

Try entering an invalid menu choice, a malformed equipment ID, an
impossible date such as `31-02-2026`, or a future date. The program
should reject the input and prompt again rather than accepting an
invalid record.

At any input prompt, enter `q` to cancel the current operation.

The application uses `fgets`-based input handling. It also checks file
input and reports malformed records rather than silently treating them
as valid.

## 8. Persistence demonstration

1.  Add a test equipment record or log a service event.
2.  Choose `0` from the main menu.
3.  The application saves the equipment and service-log data.
4.  Launch `make run` again.
5.  View all equipment or open the service history report to confirm
    that the saved data was loaded.

The save implementation writes through temporary files before replacing
the data files, reducing the risk of losing the previous file if a write
fails.

If you do not modify any data during a session, the program reports that
there are no changes to save.

## 9. Unit tests

Run the test suite from the repository root:

``` bash
make test
```

The six GoogleTest source files contain 279 test definitions in total:

  ----------------------------------------------------------------------------
  Test file                             Test definitions Coverage
  ------------------------- ---------------------------- ---------------------
  `test_date_utils.cpp`                               38 Leap years, month
                                                         lengths, date
                                                         arithmetic,
                                                         comparisons and
                                                         formatting

  `test_validation.cpp`                               59 Equipment IDs, dates,
                                                         numeric ranges, text
                                                         fields and parsing

  `test_equipment.cpp`                                54 Add, find, update,
                                                         delete, duplicate
                                                         IDs, capacity and
                                                         service logging

  `test_maintenance.cpp`                              50 Next due date, days
                                                         remaining, status
                                                         boundaries, sorting,
                                                         filtering and
                                                         summaries

  `test_file_handler.cpp`                             42 Save/load round
                                                         trips, empty or
                                                         missing files,
                                                         malformed lines and
                                                         duplicates

  `test_report.cpp`                                   36 Report content,
                                                         ordering, boundaries,
                                                         empty data and status
                                                         messages

  **Total**                                      **279** 
  ----------------------------------------------------------------------------

The test suite requires GoogleTest to be installed. A successful
application build (`make all`) does not by itself mean the test suite
has run.

## 10. Clean build files

To remove generated object files and executables:

``` bash
make clean
```

This removes the `build/` directory. It does not remove the source code
or the files in `data/`.

## 11. Known limitations

-   The application supports up to 100 equipment records and 500
    service-log entries.
-   It is a single-user command-line application.
-   Maintenance status is based on calendar dates and the computer's
    system date; running-hours-based servicing is not implemented.
-   Dates use `DD-MM-YYYY` and are restricted to years 2000--2100 for
    application records.
-   Text fields cannot contain the `|` delimiter.
-   Reports are displayed in the terminal rather than exported to a
    report file.
-   Start the application from the repository root so the relative
    `data/` paths work.
