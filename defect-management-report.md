# Learning Practice: Defect Management

## Application: North Vacation Booking

## Step 1: Classify the Findings

I performed manual testing on the North Vacation Booking application to determine whether its functionality meets the specified requirements.

### Test Results

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-01 | Book with 13 guests | An error should appear. | The application accepted 13 guests. | Fail |
| TC-02 | Book with 0 guests | An error should appear. | The application displayed "Value must be greater than or equal to 1." | Pass |
| TC-03 | Check checkout date functionality | Users should be able to specify check-in and checkout dates. | Only one date field is available. | Fail |
| TC-04 | Book the same rental on the same date | The application should prevent duplicate reservations. | The application accepted another reservation for the same rental and date. | Fail |
| TC-05 | Check the cleaning fee | A valid reservation should include a one-time $50 cleaning fee. | No price or cleaning fee was displayed during booking. | Requires investigation |

### Classification Table

| Finding | Classification | Explanation |
|---|---|---|
| 1. The application accepts 13 guests. | Product defect | The maximum number of guests allowed is 12. The application does not enforce this requirement. |
| 2. Checkout date and stay duration are missing. | Product defect | Users cannot specify their checkout date or select a stay between 1 and 31 nights. |
| 3. Duplicate reservations are accepted. | Product defect | The application allows users to reserve a rental that is already booked for the same date. |
| 4. Price and cleaning fee are not displayed. | Requires more investigation | The requirement states that a $50 cleaning fee must be included. However, further investigation is needed to determine whether the fee is calculated internally. |

The minimum guest validation worked correctly and was not classified as a defect.

## Step 2: Write a Defect Report

| Field | Information |
|---|---|
| Defect ID | DEF-001 |
| Title | Application accepts reservations with more than 12 guests |
| Date Reported | November 27, 2026 |
| Reporter | Zulbadam |
| Application or Feature | North Vacation Booking – Add Booking |
| Test Environment | macOS, Arc browser, VS Code, React application at localhost:5173, JSON Server at localhost:3001 |
| Preconditions | The application and JSON Server are running, and rental data is available. |
| Steps to Reproduce | 1. Open http://localhost:5173. 2. Click Home to load the rental data. 3. Click Add Booking. 4. Select Cozy Cabin. 5. Enter December 15, 2026, as the booking date. 6. Enter 13 in the Number of Guests field. 7. Click Confirm Booking. 8. Open the Bookings page. |
| Expected Result | The application should display an error and prevent the reservation because the maximum number of guests is 12. |
| Actual Result | The application accepted the reservation with 13 guests and displayed it on the Bookings page. |
| Severity | High |
| Priority | High |
| Status | Open |
| Related Requirement or Test Case | A reservation may include 1–12 guests. TC-01. |
| Supporting Evidence | A screenshot of the booking form with 13 guests and a screenshot of the Bookings page showing the accepted reservation should be attached. |

## Step 3: Assign Severity and Priority

| Defect | Severity | Priority | Explanation |
|---|---|---|---|
| DEF-001: Maximum guest limit is not enforced. | High | High | The application accepts invalid reservations that exceed the maximum guest limit. This could cause capacity problems and should be fixed before the next release. |
| DEF-002: Checkout date and stay duration are missing. | High | High | Users cannot specify the duration of their reservation. This affects a major booking requirement and should be fixed before the next release. |
| DEF-003: Duplicate reservations are accepted. | High | Urgent | Multiple guests can reserve the same rental on the same date. This can cause booking conflicts and customer dissatisfaction. It should be fixed immediately. |

The cleaning fee finding requires further investigation before assigning a final severity and priority.

## Conclusion

Manual testing identified three product defects and one finding that requires further investigation. The application correctly validates the minimum number of guests but does not enforce the maximum guest limit, provide checkout date functionality, or prevent duplicate reservations.

These defects should be addressed to ensure the application meets its requirements and provides a reliable booking experience.
