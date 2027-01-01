# Khelbaadi Turfs – Booking Desk and Register Import

**Torodo Full Stack Development Internship – Task 3**

A Node.js-based booking management and front-desk application designed for Khelbaadi Turfs (fictional). The system imports historical booking register data into SQLite, prevents duplicate bookings, identifies booking conflicts, and provides a daily front-desk interface for managing reservations, customer check-ins, no-shows, and payments.

---

## 1. Project Overview

The Booking Desk system digitizes the traditional turf booking register and combines it with online booking information.

The application processes booking records from CSV files, normalizes inconsistent information, and stores valid booking records in an SQLite database.

It also provides a front-desk day sheet that allows staff to view daily bookings and perform operational tasks such as checking customers in, marking no-shows, and recording payments.

### Main Objectives

- Import and normalize historical booking register records.
- Maintain consistent booking information in a structured database.
- Prevent duplicate imports when the same register is processed repeatedly.
- Identify conflicts between register bookings and online reservations.
- Display daily bookings in an easy-to-use front-desk interface.
- Support customer check-ins, no-show management, and payment recording.
- Generate import reports for reviewing processed records.

---

## 2. Features

### 2.1 Booking Register Import

The application supports importing booking records from CSV files.

Implemented functionality includes:

- Indian date format normalization.
- Booking time-range parsing.
- Venue and pitch alias normalization.
- Phone number normalization.
- Recurring booking recognition.
- Cancellation detection.
- Payment notes and payment information parsing.
- Handling inconsistent or incomplete register entries.

### 2.2 Data Normalization

The import process converts inconsistent source information into a standardized format.

Examples include:

- Standardizing date representations.
- Converting time ranges into consistent booking slots.
- Mapping venue aliases to recognized venue identifiers.
- Normalizing customer phone numbers.
- Interpreting booking and payment notes.

### 2.3 SQLite Database Integration

SQLite is used for persistent booking data storage.

The application supports:

- Structured booking records.
- Booking and payment information.
- Transactional data operations.
- Database-backed daily booking retrieval.
- Import operations designed to avoid partial writes.

### 2.4 Duplicate Prevention and Conflict Detection

The import system is designed to be repeatable and idempotent.

This means processing the same register again should not create duplicate booking records.

The system also classifies conflicts involving existing bookings, including online reservations and register entries.

Conflict handling helps protect existing reservations from accidental overwriting.

### 2.5 Front-Desk Day Sheet

The application includes a responsive front-desk interface for viewing daily bookings.

The day sheet supports:

- Viewing bookings by venue and date.
- Displaying booking information.
- Reviewing booking status.
- Managing customer check-ins.
- Marking no-shows.
- Recording payments.
- Viewing payment-related booking information.
- Printing the daily booking sheet.

### 2.6 Payment Management

The application supports recording payments through the front-desk API.

Supported payment workflows include:

- Recording cash payments.
- Recording UPI payments.
- Tracking payment amounts.
- Preventing payments from exceeding the remaining due amount.
- Maintaining payment records transactionally.

### 2.7 Automated Testing

The project includes automated tests covering:

- Register parsing.
- Date and time normalization.
- Phone number parsing.
- Import behavior.
- Duplicate prevention.
- Conflict handling.
- Import rerun behavior.
- Booking and desk operations.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js 22 | Backend runtime |
| JavaScript (ES Modules) | Application logic |
| SQLite | Database |
| HTML5 | Front-end structure |
| CSS3 | Responsive styling and print layout |
| JavaScript | Front-end interactions |
| Node.js Test Runner | Automated testing |
| CSV | Register import and reporting |
| Git and GitHub | Version control |

The application uses Node.js built-in functionality and does not require third-party runtime dependencies.

---

## 4. Project Structure

```text
torodo-task-3/
│
├── src/
│   ├── app.js
│   ├── clock.js
│   ├── csv.js
│   ├── db.js
│   ├── desk.js
│   ├── http.js
│   ├── ist.js
│   ├── phone.js
│   ├── routes.js
│   ├── seed.js
│   ├── tariff.js
│   ├── venues.js
│   │
│   └── register/
│       ├── importer.js
│       └── parse.js
│
├── public/
│   ├── desk.html
│   ├── desk.css
│   ├── desk.js
│   └── format.js
│
├── data/
│   ├── online-bookings.json
│   ├── register-export.csv
│   ├── register-sample.csv
│   ├── register-sample.expected.csv
│   ├── tariff.json
│   └── venues.json
│
├── db/
│   └── migrations/
│       └── 001_create_tables.sql
│
├── test/
│   ├── desk.test.js
│   ├── helpers.js
│   ├── import-rerun.test.js
│   ├── import-sample.test.js
│   ├── my-import.test.js
│   └── parse.test.js
│
├── tools/
│   └── import-register.js
│
├── output/
│   ├── import-report.csv
│   └── import-summary.txt
│
├── screenshots/
│   ├── day-sheet.png
│   └── day-sheet.pdf
│
├── IMPORT-NOTES.md
├── package.json
├── server.js
├── README.md
└── .gitignore
```

---

## 5. Installation and Setup

### Prerequisites

Install the following:

- Node.js version 22.13 or later.
- npm.
- Git (optional, for cloning the repository).

Check the installed versions:

```bash
node --version
npm --version
```

### Clone the Repository

```bash
git clone https://github.com/chandrakanth2775/torodo-task-3-Data-Import-and-Front-Desk-Day-Sheet.git
```

Navigate to the project directory:

```bash
cd torodo-task-3-Data-Import-and-Front-Desk-Day-Sheet
```

### Install Dependencies

The project does not require third-party runtime packages.

No separate dependency installation is required for the current implementation.

---

## 6. Running the Application

Start the application:

```bash
npm start
```

After the server starts, open:

```text
http://localhost:3000/desk.html
```

The front-desk interface allows staff to view and manage daily turf bookings.

### Run the Deterministic Demo

```bash
npm run demo
```

This starts the application with a fixed demonstration time.

---

## 7. Importing Booking Register Data

The application includes a register import utility.

To import the supplied register:

```bash
npm run import -- data/register-export.csv
```

To perform a fresh import:

```bash
npm run import -- data/register-export.csv --fresh
```

The import process:

1. Reads the CSV register.
2. Parses and normalizes booking information.
3. Validates booking details.
4. Identifies duplicate records.
5. Checks for booking conflicts.
6. Applies tariff-based pricing.
7. Allocates payment information.
8. Writes the results transactionally.
9. Generates an import report and summary.

### Import Results

The completed full-register processing run reports:

- 537 source rows processed.
- 717 lines in the generated import report.
- 541 imported booking slots.

For detailed classifications and processing information, refer to:

```text
output/import-report.csv
output/import-summary.txt
IMPORT-NOTES.md
```

---

## 8. API Documentation

The application exposes HTTP endpoints for health checks, venue information, daily booking retrieval, customer check-ins, and payment recording.

### 8.1 Health Check

**Endpoint**

```http
GET /api/health
```

Checks whether the application is running.

### 8.2 Get Venues

**Endpoint**

```http
GET /api/venues
```

Returns the configured venue and pitch information.

### 8.3 Get Daily Booking Sheet

**Endpoint**

```http
GET /api/desk/day?venue=VN&date=2026-12-19
```

Retrieves the booking information for the requested venue and date.

### 8.4 Customer Check-In

**Endpoint**

```http
POST /api/desk/bookings/:id/checkin
```

Records a customer check-in or the applicable no-show action.

The request body follows the check-in operation's supported payload.

### 8.5 Record Payment

**Endpoint**

```http
POST /api/desk/bookings/:id/payments
```

Records a payment against a booking.

The system supports cash and UPI payment workflows and validates the amount against the outstanding balance.

---

## 9. Automated Testing

The project uses the built-in Node.js test runner.

Run all tests:

```bash
npm test
```

### Test Coverage

The test suite covers:

- Register parsing and normalization.
- Date and time handling.
- Venue and pitch mapping.
- Phone number parsing.
- Import processing.
- Duplicate import prevention.
- Import reruns.
- Conflict classification.
- Front-desk booking operations.
- Check-in and payment behavior.

**Verification result:** 33 tests passed, 0 failed.

---

## 10. Screenshots and Reports

The repository includes generated project evidence.

### Day Sheet Screenshot

```text
screenshots/day-sheet.png
```

A visual preview of the front-desk daily booking sheet.

### Printable Day Sheet

```text
screenshots/day-sheet.pdf
```

A printable A4 landscape version of the daily booking sheet.

### Import Reports

```text
output/import-report.csv
output/import-summary.txt
```

These files provide information about the register import and its processing results.

---

## 11. Reviewer Walkthrough

The following steps can be used to verify the completed implementation.

1. Clone the repository.
2. Check that Node.js 22 or later is installed.
3. Run `npm test` and verify that all tests pass.
4. Run the register import using the supplied CSV file.
5. Review the generated import report and summary.
6. Start the application using `npm start`.
7. Open `http://localhost:3000/desk.html`.
8. Select venue `VN` and date `2026-12-19`.
9. Review the displayed booking information.
10. Test the customer check-in and no-show workflows.
11. Record a cash or UPI payment within the remaining due amount.
12. Print the daily booking sheet and inspect the output.

---

## 12. Implementation Highlights

The main implementation is organized into separate modules to keep responsibilities clear.

- **Register parser:** Handles source register data and normalization.
- **Importer:** Coordinates booking import, duplicate handling, conflict classification, and payment allocation.
- **Database module:** Handles SQLite database operations.
- **Desk module:** Implements daily booking, check-in, and payment functionality.
- **Routes module:** Defines the application's HTTP API.
- **Front-end modules:** Provide the responsive booking desk and print layout.
- **Test modules:** Verify parsing, import, and operational behavior.

---

## 13. Future Improvements

Potential future enhancements include:

- Authentication and role-based staff access.
- Online booking synchronization.
- Automated booking reminders.
- Advanced revenue and occupancy reports.
- Customer booking history.
- Payment gateway integration.
- Multi-venue management.
- Cloud database deployment.
- Audit logs for administrative actions.

These are possible future enhancements and are not claimed as completed features.

---

## 14. Conclusion

The Khelbaadi Turfs Booking Desk project provides a structured approach to importing historical booking records and managing daily front-desk operations.

It combines CSV data processing, normalization, SQLite storage, duplicate prevention, conflict classification, booking management, check-in operations, and payment recording in a single Node.js application.

The implementation includes automated tests, import reports, and visual documentation to support verification and review.

**Project:** Torodo Full Stack Development – Task 3  
**Repository:** [GitHub – Torodo Task 3](https://github.com/chandrakanth2775/torodo-task-3-Data-Import-and-Front-Desk-Day-Sheet)  
**Runtime:** Node.js 22.13+  
**Test Status:** 33 passing tests
