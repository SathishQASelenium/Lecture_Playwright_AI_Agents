# CURA Healthcare Make Appointment Test Plan

## Application Overview

CURA Healthcare Make Appointment Test Plan - Comprehensive testing of the complete appointment booking workflow from login to confirmation, including form validation, dropdown selection, checkbox handling, date picker functionality, and successful appointment confirmation.

## Test Scenarios

### 1. Complete Make Appointment Flow

**Seed:** `tests/seed.spec.js`

#### 1.1. Test Successful Make Appointment with Valid Credentials

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to https://katalon-demo-cura.herokuapp.com/
    - expect: CURA Healthcare homepage is displayed
    - expect: 'Make Appointment' button is visible and clickable
  2. Click on the 'Make Appointment' button
    - expect: Login page is displayed
    - expect: Username field is visible
    - expect: Password field is visible
    - expect: Login button is visible
  3. Click on the Username field and enter 'John Doe'
    - expect: Username is entered successfully
  4. Click on the Password field and enter 'ThisIsNotAPassword'
    - expect: Password is entered successfully
  5. Click the 'Login' button
    - expect: User is authenticated
    - expect: Appointment form page is displayed
    - expect: URL changes to appointment page
  6. Verify the appointment form loads with all required fields
    - expect: Make Appointment form is displayed
    - expect: All form fields are visible

#### 1.2. Test Facility Dropdown Selection

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the Make Appointment page after successful login
    - expect: Make Appointment form is displayed
    - expect: Facility dropdown is visible with default value
  2. Verify the default facility is 'Tokyo CURA Healthcare Center'
    - expect: Current facility selected is 'Tokyo CURA Healthcare Center'
    - expect: Dropdown shows Tokyo as selected
  3. Click on the Facility dropdown to expand it
    - expect: Dropdown opens showing all available facilities
  4. Verify all facility options are displayed
    - expect: All three facility options are visible
    - expect: Options include: Tokyo CURA Healthcare Center, Hongkong CURA Healthcare Center, Seoul CURA Healthcare Center
  5. Keep the default selection and proceed
    - expect: Facility selection remains as Tokyo CURA Healthcare Center

#### 1.3. Test Healthcare Program Selection (Medicare)

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the Make Appointment page after successful login
    - expect: Make Appointment form is displayed
  2. Locate the Healthcare Program section
    - expect: Healthcare Program section is visible with radio button options
  3. Verify that Medicare radio button is selected by default
    - expect: Medicare option is pre-selected (checked)
    - expect: Medicaid and None options are unchecked
  4. Keep Medicare selected and proceed with the appointment booking
    - expect: Medicare remains as the selected option

#### 1.4. Test Hospital Readmission Checkbox

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the Make Appointment page after successful login
    - expect: Make Appointment form is displayed
  2. Locate the 'Apply for hospital readmission' checkbox
    - expect: 'Apply for hospital readmission' checkbox is visible
  3. Verify the checkbox is in unchecked state
    - expect: Checkbox is unchecked (not selected)
  4. Keep the checkbox unchecked as required and proceed
    - expect: Checkbox remains unchecked

#### 1.5. Test Visit Date Selection (25/03/2026)

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the Make Appointment page after successful login
    - expect: Make Appointment form is displayed
  2. Locate the Visit Date field
    - expect: Visit Date field is visible and empty with placeholder 'dd/mm/yyyy'
  3. Click on the Visit Date field to open the date picker
    - expect: Date picker calendar appears showing March 2026
  4. Verify the date picker displays March 2026
    - expect: Calendar is open and showing the current month (March 2026)
  5. Locate day 25 in the calendar
    - expect: Date 25 is highlighted/clickable in the calendar
  6. Click on day 25 in the calendar
    - expect: Visit Date field now shows '25/03/2026'
    - expect: Calendar picker closes automatically
  7. Verify the date has been correctly selected
    - expect: Date remains as 25/03/2026 in the field

#### 1.6. Test Comment Field (Optional)

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the Make Appointment page after successful login
    - expect: Make Appointment form is displayed with all fields
  2. Locate the Comment field
    - expect: Comment field is visible and empty
  3. Verify the field is not marked as required
    - expect: Comment field is optional (can be left empty)

#### 1.7. Test Form Submission - Book Appointment Button

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Verify all appointment form fields are correctly filled before submission
    - expect: Make Appointment form is fully filled
    - expect: All required fields have valid data
    - expect: Facility: Tokyo CURA Healthcare Center
    - expect: Healthcare Program: Medicare
    - expect: Hospital readmission: No
    - expect: Visit Date: 25/03/2026
  2. Locate the 'Book Appointment' button
    - expect: 'Book Appointment' button is visible and enabled
  3. Click the 'Book Appointment' button
    - expect: Page processes the form submission
    - expect: Loading indicator may appear
    - expect: Page redirects to confirmation page

#### 1.8. Test Appointment Confirmation Page Display

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. After clicking 'Book Appointment', navigate to confirmation page
    - expect: Appointment confirmation page is displayed
    - expect: URL changes to appointment.php#summary
    - expect: Page title shows 'CURA Healthcare Service'
  2. Verify the confirmation page heading is displayed
    - expect: Page displays 'Appointment Confirmation' heading
  3. Verify the confirmation message is shown
    - expect: Confirmation message appears: 'Please be informed that your appointment has been booked as following:'

#### 1.9. Test Confirmation Details Display

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the confirmation page after successful appointment booking
    - expect: Appointment Confirmation page is displayed
  2. Verify Facility details in confirmation
    - expect: Facility section shows: 'Tokyo CURA Healthcare Center'
  3. Verify hospital readmission details in confirmation
    - expect: Apply for hospital readmission section shows: 'No'
  4. Verify healthcare program details in confirmation
    - expect: Healthcare Program section shows: 'Medicare'
  5. Verify visit date details in confirmation
    - expect: Visit Date section shows: '25/03/2026'
  6. Verify comment section in confirmation
    - expect: Comment section is displayed (may be empty if no comment was entered)

#### 1.10. Test Go to Homepage Link on Confirmation Page

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the confirmation page after successful appointment booking
    - expect: Appointment confirmation page is displayed
  2. Locate the 'Go to Homepage' link
    - expect: 'Go to Homepage' link is visible at the bottom of the confirmation
  3. Verify the link functionality
    - expect: Link is clickable and navigates back to homepage
  4. Do not click the link (just verify its presence)
    - expect: User remains on confirmation page or navigates successfully
    - expect: URL remains at appointment.php#summary

#### 1.11. Test Navigation Menu After Appointment

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to the confirmation page after successful appointment booking
    - expect: Appointment confirmation page is displayed
  2. Verify top navigation menu is displayed
    - expect: Navigation menu shows updated options: Home, History, Profile, Logout
  3. Verify History link is present in navigation
    - expect: 'History' link is available (allows viewing previous appointments)
  4. Verify Profile link is present in navigation
    - expect: 'Profile' link is available
  5. Verify Logout link is present in navigation
    - expect: 'Logout' link is available

#### 1.12. Test Complete End-to-End Appointment Booking Journey

**File:** `tests/cura/make-appointment.spec.ts`

**Steps:**
  1. Navigate to https://katalon-demo-cura.herokuapp.com/
    - expect: CURA Healthcare application homepage is loaded
  2. Click Make Appointment button
    - expect: Make Appointment button is clicked
    - expect: Login page loads
  3. Enter login credentials
    - expect: User enters credentials: Username=John Doe, Password=ThisIsNotAPassword
  4. Click Login button
    - expect: Login is successful
    - expect: Appointment form page loads
  5. Fill all required appointment form fields with correct values
    - expect: Appointment form is filled with:
    - expect: Facility: Tokyo CURA Healthcare Center
    - expect: Hospital Readmission: No (unchecked)
    - expect: Healthcare Program: Medicare
    - expect: Visit Date: 25/03/2026
  6. Click Book Appointment button
    - expect: Form is submitted successfully
  7. Verify the appointment confirmation page displays all details correctly
    - expect: Appointment Confirmation page displays with message: 'Please be informed that your appointment has been booked as following:'
    - expect: All entered details are correctly displayed in confirmation
    - expect: Facility: Tokyo CURA Healthcare Center
    - expect: Apply for hospital readmission: No
    - expect: Healthcare Program: Medicare
    - expect: Visit Date: 25/03/2026
