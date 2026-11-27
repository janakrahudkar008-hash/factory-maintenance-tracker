# Project Reflection --- Factory Equipment Preventive Maintenance Tracker

## 1. Project overview

I developed the Factory Equipment Preventive Maintenance Tracker as an
individual C programming project based on a practical manufacturing
problem: keeping track of equipment servicing in a workshop.

In a factory, machines such as lathes, drills, compressors, conveyors
and generators need periodic maintenance. If service dates are recorded
manually in registers or scattered spreadsheets, it can become difficult
to notice upcoming service requirements, maintain a consistent service
history, and prepare an overview of equipment condition.

The aim of this project was to build a command-line application that
stores equipment details, records service events, calculates upcoming
service dates, classifies maintenance status, and generates useful
reports.

## 2. What I implemented

The application is divided into modules, with each module responsible
for a specific part of the system:

-   **Date utilities:** calendar calculations, leap-year handling, date
    comparison and date formatting.
-   **Validation:** checking equipment IDs, dates, numeric values, text
    fields and menu input.
-   **Equipment management:** adding, finding, updating and deleting
    equipment, and recording service events.
-   **Maintenance logic:** calculating next service dates and days
    remaining, determining status, sorting and filtering equipment, and
    calculating fleet statistics.
-   **File handling:** loading and saving equipment and service records
    using text files.
-   **Reports:** displaying equipment tables, due and overdue reports,
    fleet summaries and service history.
-   **Main application:** presenting the menu and coordinating the
    modules.

The project uses structures to represent equipment, service records and
dates. Enumerations represent equipment types, maintenance states and
function status codes. Fixed-size arrays are used for the equipment list
and service log.

## 3. Technical learning

### Modular programming in C

One of the main things I learned was how to organise a multi-file C
program instead of placing the entire application in one source file.
Header files expose the functions and data types required by other
modules, while implementation files contain the actual logic.

This separation makes the code easier to navigate, test and maintain. It
also helped me understand why a module should have a clear
responsibility and why the main application should coordinate operations
instead of containing every calculation itself.

### Structures, pointers and enumerations

The project uses structures such as `Equipment_t`, `ServiceRecord_t`,
`Date_t`, `EquipmentList_t` and `ServiceLog_t` to group related
information.

Passing structures through pointers allows functions to work with the
application's records without repeatedly copying large collections. The
use of `const` for inputs that should not be modified also makes
function interfaces clearer.

Enumerations provide meaningful names for equipment types, maintenance
statuses and error codes instead of relying on unexplained numeric
values.

### Date calculations and maintenance decisions

The maintenance calculation was an important part of the project because
the application must work across month boundaries, year boundaries and
leap years.

The program calculates the next service date by adding the configured
service interval to the last service date. It then compares that date
with the current system date to calculate the days remaining.

I also implemented a clear status priority: equipment marked as under
repair remains `UNDER REPAIR`, regardless of its calculated due date.
Otherwise, the program distinguishes between overdue, due-soon and
normal equipment. This helped me understand how a real-world rule can be
converted into a precise decision process and tested at its boundary
conditions.

### File handling and data persistence

I learned how to store structured records in text files and reconstruct
them when the application starts. The project uses a delimiter-separated
format and validates data while loading it.

I also learned that file handling requires more than simply calling
`fopen` and `fprintf`. The program checks file operations, handles
malformed records, closes files, and uses temporary files before
replacing saved data. This is important because a maintenance record
should not be lost simply because a save operation fails partway
through.

### Unit testing

The project includes C++ GoogleTest files for the C modules. The tests
cover normal cases, invalid inputs and boundary conditions, including
date boundaries, duplicate equipment IDs, full collections, malformed
files and maintenance status thresholds.

Writing functions with clear inputs and return codes makes them easier
to test independently. The test structure also encouraged me to think
about what should happen when an operation fails, not only when it
succeeds.

## 4. Engineering decisions

A few design choices shaped the project:

1.  **Command-line interface:** I chose a menu-driven interface to keep
    the project focused on the data model, calculations, validation and
    file handling rather than spending most of the development effort on
    a graphical interface.
2.  **Text-file storage:** Text files make the records easy to inspect
    and keep the project independent of a database server. The trade-off
    is that the application is intended for one user and a relatively
    small data set.
3.  **Fixed-size arrays:** The project uses limits of 100 equipment
    records and 500 service records. This keeps memory management
    straightforward for the scope of the project, but it limits
    scalability.
4.  **Separate maintenance and report modules:** The maintenance module
    performs calculations and decisions, while the report module
    presents the results. This avoids mixing business rules with output
    formatting.
5.  **Status return codes:** Functions return a `Status_t` value so that
    errors can be handled by the calling code. This makes failure
    conditions explicit and consistent.

## 5. Testing and reliability

The repository contains six GoogleTest source files with 279 test
definitions across date utilities, validation, equipment management,
maintenance logic, file handling and reports.

The test coverage is not limited to successful operations. It also
considers invalid IDs, impossible dates, values outside permitted
ranges, duplicate records, missing equipment, full collections and
malformed file lines.

An important design goal is that a failed data-changing operation should
not leave a partially updated record. This is particularly relevant when
adding equipment or logging a service event, where more than one piece
of application data may need to remain consistent.

## 6. Limitations and what I would improve

The current version is a functional foundation, but it has limitations:

-   It supports only one user at a time and has no login or role-based
    access.
-   Equipment and service records are stored in fixed-size arrays.
-   Maintenance scheduling is date-based; servicing based on accumulated
    running hours is not implemented.
-   Reports are displayed on screen and are not exported to CSV or PDF.
-   Updating equipment requires entering the complete record again
    rather than editing one field.
-   The application does not provide automatic email or message
    reminders.
-   It does not connect to sensors or an industrial monitoring system.

If I extend the project, I would first consider adding CSV report export
and field-level editing. After that, I would look at dynamic storage or
database support, user roles, and reminders. A further engineering
extension could use machine running-hour data from sensors to support
condition- or usage-based maintenance planning.

## 7. Overall reflection

This project helped me connect C programming concepts with a practical
engineering use case. It required more than writing menu options: I had
to think about how records are represented, how data is validated, how
dates are calculated, how files are kept consistent, and how each module
can be tested.

The most useful learning outcome was understanding how to build a
program as a set of cooperating modules with clear interfaces. I also
gained a better appreciation for boundary testing and error handling. A
program that works for valid sample input is not enough; it should also
behave predictably when the user enters incorrect data or when stored
files contain invalid records.

Overall, the project gave me practical experience in structured C
programming, file handling, modular design, and unit testing, while
applying those skills to an equipment-maintenance problem found in
manufacturing.
