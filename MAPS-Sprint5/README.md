# MAPS Bird Data Management System

## Project Overview

The MAPS Bird Data Management System is a PHP and MySQL application developed to support bird monitoring and data management for the Ohio Department of Natural Resources (ODNR).

The application replaces manual paper-based record management with a digital system that allows users to enter, view, edit, and search bird records.

The system supports 13 nets, eight collection days per season, and collection years from 2016 through 2026, excluding 2024. The year 2024 is represented as no data collected rather than zero birds.

## Technologies Used

- HTML
- CSS
- PHP
- MySQL
- XAMPP
- Visual Studio Code
- GitHub
- Trello

## Sprint 5 - Working Prototype

- Created a relational MySQL database.
- Developed a working bird entry form.
- Connected the website to the database.
- Implemented initial data validation.
- Supported 13 nets and eight collection days.
- Implemented historical year filtering.
- Created the technology decision matrix.

## Sprint 6 - Core Feature Development

- Added individual bird record viewing.
- Implemented editing and updating existing records.
- Added search filters for year, species, and net.
- Updated band-size and status options.
- Improved validation and error handling.
- Tested record submission and data persistence.

## Sprint 7 - Feature Development and Refinement

- Improved keyboard navigation and focus visibility.
- Improved text contrast and readability.
- Increased button and input field sizes.
- Improved responsive layouts for smaller screens.
- Added more specific validation error messages.
- Improved search result messages.
- Added matching record counts.
- Improved keyboard accessibility for the records table.
- Performed regression testing on existing features.
- Preserved the distinction between missing data and zero values.
- Maintained the 2024 no-data rule.

## Sprint 8 - Semester Review and Prototype Refinement

- Reviewed completed and unfinished project requirements.
- Improved database failure recovery.
- Preserved submitted form information during database failures.
- Improved database error messages and recovery instructions.
- Standardized missing information as Not specified.
- Improved duplicate record warnings.
- Improved accessibility for table headings and record action links.
- Prepared a repeatable prototype demonstration.
- Reviewed data quality rules and limitations.
- Completed eight final regression tests.
- Updated project documentation.
- Identified priorities for Senior Project 2.

## Setup Instructions

1. Install XAMPP and Visual Studio Code.
2. Start Apache and MySQL in XAMPP.
3. Open the MAPS-Sprint5 project folder in Visual Studio Code.
4. For a new installation, open http://localhost/phpmyadmin and import database/schema.sql.
5. Create a restricted local database account with SELECT, INSERT, and UPDATE permissions on the maps database.
6. Copy src/config.example.php to src/config.local.php and configure the local database credentials.
7. Open the Visual Studio Code terminal from the project folder.
8. Run the following PowerShell command:

```powershell
& 'C:\xampp\php\php.exe' -S localhost:8000 -t public
```

9. Open http://localhost:8000 in a web browser.

Keep the terminal running while using the application.

Do not reimport the initial database schema over an existing database without reviewing the changes.

## User Instructions

### Adding a Bird Record

1. Open the Bird Entry section.
2. Enter the required collection information.
3. Complete optional fields when information is available.
4. Click Save Bird Record.
5. Verify the confirmation message and saved information.

### Searching for Records

1. Open the Saved Records section.
2. Select a year, species, or net.
3. Click Search Records.
4. Review the matching records and result count.
5. Click Clear Filters to reset the search.

### Viewing and Editing Records

1. Locate the desired bird record.
2. Click View to display its information.
3. Click Edit to make corrections.
4. Click Save Changes.
5. Verify that the updated information is correct.

### Recovering from Database Errors

1. Review the displayed database error message.
2. Keep the current form open.
3. Check that MySQL is running in XAMPP.
4. Check the saved records in a separate browser tab before retrying.
5. Return to the form and retry the submission if the record was not saved.
6. Verify that the record was saved successfully without duplication.

## Project Structure

- database/ - Database schema and table definitions.
- docs/ - Technology decisions, assumptions, and testing documentation.
- public/ - Website interface and application functionality.
- src/ - Database connection and server-side validation.
- tests/ - Application validation tests.
- README.md - Project overview, setup, and user documentation.
- .gitignore - Excludes private configuration files from Git.

## System Architecture

The application uses a PHP and MySQL architecture.

- HTML and CSS provide the user interface.
- PHP processes user requests and application operations.
- Server-side validation checks submitted information.
- PDO provides database connectivity and parameterized SQL queries.
- MySQL stores bird records and related collection information.
- Database transactions support consistent record saving and updates.

## Database Structure

| Table | Purpose |
|---|---|
| birds | Stores individual bird capture records |
| collection_days | Stores collection dates, years, and day numbers |
| species | Stores bird species information |
| band_sizes | Stores supported band size and status codes |
| nets | Stores monitoring net information |
| seasons | Stores collection season information |

The relational database organizes information into separate tables to improve consistency and reduce unnecessary duplication.

## Testing

The application was tested for the following:

- Successful bird record submission.
- Viewing existing bird records.
- Editing and updating records.
- Searching by year, species, and net.
- Combined search filters.
- Clearing search filters.
- Missing required fields.
- Invalid measurements.
- Database connectivity.
- Database error handling.
- Form information preservation.
- Data persistence after refreshing.
- Responsive design and keyboard navigation.
- Correct representation of 2024 as no data collected.

## Sprint 7 Regression Testing

| Test Category | Result |
|---|---|
| Core Record Workflow | Pass |
| Data Validation | Pass |
| Search and Filtering | Pass |
| Data Integrity | Pass |
| 2024 No-Data Handling | Pass |
| Accessibility and Responsiveness | Pass |
| Failure Handling | Needs Confirmation |

The remaining database failure recovery issue was addressed and retested during Sprint 8.

## Sprint 8 Final Regression Testing

Testing Date: December 1, 2026

| Test Category | Result |
|---|---|
| Valid Record Entry | Pass |
| Invalid or Missing Information | Pass |
| Record Persistence and Editing | Pass |
| Search and Filtering | Pass |
| No Matching Results | Pass |
| 2024 No-Data Handling | Pass |
| Keyboard Accessibility and Responsive Design | Pass |
| Database Failure and Recovery | Pass |

### Testing Summary

- Total tests: 8
- Passed: 8
- Failed: 0
- Pass rate: 100%

Testing was conducted locally using synthetic bird records. These results demonstrate the tested prototype functionality but do not establish production readiness.

## Data Quality

- Supported collection years are 2016-2023, 2025, and 2026.
- No data was collected in 2024.
- Collection days range from 1 to 8.
- Net numbers range from 1 to 13.
- Collection date, capture time, day, net, and species are required.
- Missing information must not be interpreted as zero.
- Missing optional values are displayed as Not specified.
- Optional fields may remain blank when information is unavailable.
- Historical records must not be fabricated.
- Unclear scientific values require stakeholder confirmation.
- Synthetic records are used for development and testing.
- Band-size and status options include 0, 0A, 1, 1A, 1A (ss), 1B, 2, 3, R, and U.
- R represents recapture and U represents unbanded.
- Unknown and not-applicable values require separate definitions in future development.

## Prototype Demonstration

1. Open the MAPS website.
2. Explain the purpose of the application.
3. Enter and save a synthetic bird record.
4. Display the successful save confirmation.
5. Search for the saved record.
6. View and edit the record.
7. Demonstrate invalid data validation.
8. Demonstrate missing information handling.
9. Filter records by 2024.
10. Explain database failure recovery.
11. Discuss current limitations and future improvements.

## Peer Review

Peer review is pending. Feedback will be documented and evaluated when received.

## Security

The application uses parameterized SQL queries, CSRF protection, and server-side validation to improve data security.

Local database credentials must remain in config.local.php and must not be uploaded to GitHub.

Permanent deletion is not implemented to protect historical research records. Users can correct existing records through the Edit feature.

The application is currently intended for local development and testing. Authentication, authorization, and a security review are needed before public deployment.

## Current Limitations

- Actual historical bird records have not been imported.
- Scientific validation rules require stakeholder confirmation.
- Peer review feedback has not yet been received.
- Unknown and not-applicable values are not separately classified.
- Authentication and authorization have not been implemented.
- Reporting and visualization are not implemented.
- Database backup and export features require further development.
- Production deployment has not been completed.

## Dependencies

- PHP 8 or higher
- PDO MySQL
- MySQL or compatible MariaDB
- XAMPP for local development

No additional Composer packages or JavaScript dependencies are required.

## GitHub Repository

https://github.com/hsesay9699/maps-sprint5

## Senior Project 2 Handoff

| Priority | Task |
|---|---|
| High | Confirm scientific data definitions with stakeholders |
| High | Obtain and verify actual historical bird records |
| High | Improve scientific validation and data quality controls |
| High | Develop authentication and authorization |
| High | Establish historical data import procedures |
| Medium | Develop reporting and visualization features |
| Medium | Implement database backup and export features |
| Medium | Complete peer review and stakeholder feedback |
| Medium | Continue accessibility and usability improvements |
| Low | Prepare for production deployment after security review |

## Semester Summary

The MAPS Bird Data Management System progressed from an initial working prototype to a more reliable and accessible record management application.

The current prototype supports bird record entry, viewing, editing, searching, validation, and database failure recovery.

All eight Sprint 8 regression tests passed during local testing. The project provides a foundation for continued development in Senior Project 2.

Historical data integration, stakeholder validation, reporting, security improvements, and production deployment remain future development priorities.