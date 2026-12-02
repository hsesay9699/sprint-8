# MAPS Testing and Trello Documentation

## Sprint 5 Testing and Trello

### Manual Acceptance Tests

| Test | Expected Result |
|---|---|
| Valid capture | Saved confirmation and new row |
| Required fields | Missing required fields rejected |
| Invalid date/year | Invalid dates and 2024 rejected |
| Net/day constraints | Invalid net and day rejected |
| Measurement | Invalid measurements rejected |
| Band size | Unapproved values rejected |
| Collection conflict | Conflicting collection dates rejected |
| Suspicious duplicate | Duplicate record rejected |
| Persistence | Record remains after refreshing |
| Database | Saved record present in MySQL |
| Year filter | 2024 displays no data collected |
| Record not found | No matching records message |
| Server error | Clear error without exposing credentials |
| Responsive | Form usable and table scrolls |

Run `php tests/validation-test.php` or use the XAMPP PHP executable for isolated validation checks.

Full database testing requires MySQL/MariaDB and PDO MySQL.

### Sprint 5 Trello Cards

- Evaluate and choose technology stack.
- Set up public GitHub repository.
- Implement relational database schema.
- Build bird entry and records interface.
- Implement data validation.
- Confirm approved band sizes and prior designs.
- Test prototype locally.
- Update repository and submit.

## Sprint 6 Testing Results

| Test | Result |
|---|---|
| View individual bird records | Passed |
| Edit and update records | Passed |
| Filter by year, species, and net | Passed |
| Clear search filters | Passed |
| Missing required fields | Passed |
| Invalid measurements | Passed |
| Band-size and status options | Passed |
| 2024 historical year display | Passed |
| Database error handling | Passed |
| Data persistence after refreshing | Passed |
| Responsive design | Passed |
| Keyboard navigation | Passed |

The MAPS application successfully allows users to view, edit, and search existing bird records. Updated records are saved in the MySQL database.

The supplied band-size and status options are available, but their scientific rules still require client confirmation.

## Sprint 7 - Feature Development and Refinement

### Sprint Goal

Improve the reliability, usability, accessibility, and data quality of the existing MAPS website through feature refinement, peer feedback, and regression testing.

### Completed Improvements

- Improved keyboard focus indicators.
- Improved text and input field contrast.
- Increased button and input sizes.
- Improved layouts for smaller screens.
- Added clearer validation messages.
- Added matching record counts.
- Improved no-results messages.
- Improved keyboard accessibility for the records table.
- Maintained existing record management functionality.
- Preserved the 2024 no-data rule.

## Sprint 7 Regression Testing Chart

| Test Category | Expected Result | Actual Result | Status |
|---|---|---|---|
| Core record workflow | Create, save, search, view, edit and reopen records | Records saved and updated successfully | Pass |
| Data validation | Reject invalid entries and provide clear messages | Invalid entries rejected and corrected entries accepted | Pass |
| Search and filtering | Individual and combined filters work correctly | Filters, result counts and Clear Filters worked | Pass |
| Data integrity | Updates do not create duplicate records or lose information | Record ID remained unchanged and updates persisted | Pass |
| 2024 no-data handling | Display no data collected instead of zero birds | Correct no-data message displayed | Pass |
| Accessibility and responsiveness | Keyboard navigation, readable text and responsive layouts | Accessibility and responsive checks worked | Pass |
| Failure handling | Display safe error messages, preserve entered data and recover | Failure test performed; preservation of entered data remained unconfirmed | Needs confirmation |

### Testing Summary

Six regression testing categories passed during Sprint 7 local testing. Form data preservation required additional verification.

This issue was addressed and successfully retested during Sprint 8.

Synthetic records were used for testing. No actual historical bird records were fabricated.

## Sprint 7 Trello Status

The following table preserves the previously documented Sprint 7 status.

| Card | Status |
|---|---|
| Review Sprint 6 | Done |
| Improve Record Management | Done |
| Improve Data Validation | Done |
| Improve Accessibility | Done |
| Peer Review | In Progress |
| Regression Testing | In Progress |
| Update Documentation and GitHub | In Progress |
| Sprint 7 Summary | To Do |

## Sprint 7 Retrospective

Sprint 7 focused on improving the existing application rather than rebuilding it. Accessibility, validation, and search improvements made the website easier to use while preserving its existing functionality.

Regression testing helped verify that previously developed features continued to work after the updates.

## Sprint 8 - Semester Review and Prototype Refinement

### Sprint Goal

Review, refine, test, and document the existing MAPS Bird Data Management System while preparing a reliable prototype demonstration and a prioritized handoff plan for Senior Project 2.

### Completed Prototype Improvements

- Preserved submitted information during database connection failures.
- Improved database error messages and recovery instructions.
- Standardized missing information as Not specified.
- Improved duplicate record warning messages.
- Improved accessibility for table headings.
- Added accessible labels to View and Edit links.
- Maintained existing record management functionality.
- Preserved the 2024 no-data rule.

Updated file: public/index.php

## Semester Requirements Review

| Requirement | Status | Evidence | Gap or Risk | Next Step |
|---|---|---|---|---|
| Bird record entry | Complete | Local testing | Scientific rules pending | Maintain functionality |
| Database integration | Complete | Working MySQL prototype | Local environment only | Improve deployment readiness |
| View and edit records | Complete | Regression testing | No audit history | Consider audit logging |
| Search and filtering | Complete | Regression testing | Limited filter options | Expand if required |
| Data validation | Partial | validation.php and testing | Scientific rules unconfirmed | Stakeholder validation |
| 2024 no-data handling | Complete | Regression testing | None identified in tested workflow | Preserve rule |
| Accessibility | Partial | Keyboard and responsive testing | Full accessibility audit pending | Continue improvements |
| Database failure recovery | Complete | Sprint 8 recovery test | Additional failure scenarios untested | Expand reliability testing |
| Historical data digitization | Not Started | No actual historical records imported | Source data required | Obtain verified records |
| Peer review | Not Started | No feedback received | External feedback unavailable | Request feedback |
| Reporting and visualization | Deferred | Future development | Confirmed data required | Senior Project 2 |
| Authentication and authorization | Not Started | Local prototype | Security risk before deployment | Senior Project 2 |
| Production deployment | Deferred | Local development environment | Security and hosting requirements | Senior Project 2 |

### Project Strengths

- Functional bird record management workflow.
- Relational database with server-side validation.
- Correct representation of missing information and 2024 no-data status.

### Project Gaps

- Scientific data definitions require stakeholder confirmation.
- Historical data has not been imported.
- Authentication and production security remain unfinished.

## Sprint 8 Final Regression Testing

Testing Date: December 1, 2026

Testing Environment: XAMPP, PHP, MySQL, Visual Studio Code, and localhost.

| Test | Action/Input | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| Valid record entry | TEST-S8-002 | Record saved and displayed correctly | Record saved successfully | Pass |
| Invalid or missing information | 2024 date and missing species | Invalid information rejected | Validation worked correctly | Pass |
| Record persistence and editing | Change weight from 75 to 78 | Updated information persists | Changes remained after refresh | Pass |
| Search and filtering | 2026, American Robin, Net 5 | Matching records displayed | Filters and result counts worked | Pass |
| No matching results | XYZTestBird | Helpful no-results message | Correct message displayed | Pass |
| 2024 no-data handling | Filter by 2024 | No-data message displayed | Correct message displayed | Pass |
| Keyboard and responsive design | Keyboard navigation and mobile view | Accessible and readable interface | Navigation and layout worked | Pass |
| Database failure and recovery | Stop and restart MySQL using TEST-S8-004 | Preserve information and recover | Information retained and record saved once | Pass |

### Final Testing Summary

- Total tests: 8
- Passed: 8
- Failed: 0
- Pass rate: 100%

All eight final regression tests passed during local manual testing.

Synthetic bird records were used for testing. These results demonstrate the tested prototype functionality but do not establish production readiness.

## Prototype Demonstration

The demonstration includes the following steps:

1. Introduce the MAPS Bird Data Management System.
2. Explain the existing paper-based record management problem.
3. Enter and save a synthetic bird record.
4. Display the successful save confirmation.
5. Search for the saved record.
6. View and edit the record.
7. Demonstrate invalid data validation.
8. Demonstrate missing information handling.
9. Display the 2024 no-data message.
10. Explain database failure recovery.
11. Discuss limitations and Senior Project 2 priorities.

## Data Quality and Assumptions

- The system supports 13 nets.
- Each season supports eight collection days.
- Supported years are 2016-2023, 2025, and 2026.
- No data was collected in 2024.
- Missing information does not represent zero.
- Optional fields may remain blank.
- Missing optional information is displayed as Not specified.
- Historical records must not be fabricated.
- Synthetic records are used for testing and demonstration.
- Band-size and status options include 0, 0A, 1, 1A, 1A (ss), 1B, 2, 3, R, and U.
- R represents recapture.
- U represents unbanded.
- Scientific validation rules require stakeholder confirmation.
- Unknown and not-applicable values require further classification.

## Peer Review and Feedback

Peer review feedback has not yet been received.

Feedback will be evaluated and documented when available. No changes are attributed to peer feedback at this time.

## Outstanding Stakeholder Questions

- What are the approved scientific measurement ranges?
- What validation rules apply to band sizes and status codes?
- What age and sex codes should be supported?
- How should unknown and not-applicable values be classified?
- What procedures should be followed when importing historical records?
- What reporting and visualization features are required?
- What user roles and permissions are needed?

## Sprint 8 Trello Status

| Card | Status |
|---|---|
| Sprint 8 Goal | Defined |
| Semester Requirements Review | Done |
| Prototype Refinement | Done |
| Prototype Demonstration | Done |
| Data Quality Review | Done |
| Final Regression Testing | Done |
| Final Project Documentation | In Progress |
| Senior Project 2 Backlog | To Do |
| Semester Report and Presentation | To Do |
| Semester Review & Handoff | To Do |

## Remaining Tasks and Limitations

- Complete peer review and stakeholder feedback.
- Confirm scientific validation rules.
- Obtain and verify actual historical bird records.
- Improve classification of missing and not-applicable values.
- Implement authentication and authorization.
- Develop reporting and visualization features.
- Implement backup and export functionality.
- Conduct additional accessibility and security testing.
- Prepare for future production deployment.

## Senior Project 2 Handoff Recommendations

| Priority | Task | Dependency |
|---|---|---|
| High | Confirm scientific data definitions | Stakeholder feedback |
| High | Obtain and verify historical records | Access to source records |
| High | Improve scientific validation | Confirmed data definitions |
| High | Implement historical data import | Verified historical records |
| High | Implement authentication and authorization | User role requirements |
| Medium | Develop reporting and visualization | Verified data and reporting requirements |
| Medium | Implement backup and export | Database requirements |
| Medium | Improve accessibility and usability | User testing and feedback |
| Medium | Complete peer review | Reviewer availability |
| Low | Prepare production deployment | Security review and hosting requirements |

## Sprint 8 Retrospective

Sprint 8 focused on reviewing semester accomplishments, refining the existing prototype, and preparing the project for Senior Project 2.

The primary technical improvement addressed database failure recovery. Submitted information is now preserved during the tested database connection failure scenario, allowing users to recover without reentering their information.

Additional improvements included clearer error messages, consistent missing-value displays, and improved accessibility.

All eight final regression tests passed during local testing. The project now provides a functional prototype for continued development.

Future work will focus on stakeholder validation, historical data integration, reporting, security, and deployment readiness.

## GitHub Repository

https://github.com/hsesay9699/maps-sprint8