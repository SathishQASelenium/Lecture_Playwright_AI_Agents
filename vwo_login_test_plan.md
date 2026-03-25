# VWO Login Page Test Plan

## Application Overview

VWO Login Page Test Plan - Comprehensive testing of the login page functionality including form validation, authentication flows, UI interactions, password management, and alternative login methods.

## Test Scenarios

### 1. Form Validation Tests

**Seed:** `tests/seed.spec.js`

#### 1.1. Test Login with Empty Email Field

**File:** `tests/vwo_login/form-validation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: Email field is focused and visible
  2. Leave the email field empty and click the 'Sign in' button
    - expect: Error message is displayed near the email field
    - expect: User remains on the login page
    - expect: Form is not submitted

#### 1.2. Test Login with Empty Password Field

**File:** `tests/vwo_login/form-validation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Enter a valid email in the email field
    - expect: Email is entered successfully
  3. Leave the password field empty and click the 'Sign in' button
    - expect: Error message is displayed near the password field
    - expect: User remains on the login page

#### 1.3. Test Login with Invalid Email Format

**File:** `tests/vwo_login/form-validation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Enter invalid email format like 'invalidemail' (without @)
    - expect: Email is entered in the field
  3. Enter any password and click the 'Sign in' button
    - expect: Error message is displayed indicating invalid email format
    - expect: User remains on the login page

#### 1.4. Test Login with Both Fields Empty

**File:** `tests/vwo_login/form-validation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed with empty fields
  2. Click the 'Sign in' button without entering any credentials
    - expect: Error messages are displayed for both email and password fields
    - expect: User remains on the login page

### 2. Authentication Tests

**Seed:** `tests/seed.spec.js`

#### 2.1. Test Login with Invalid Credentials

**File:** `tests/vwo_login/authentication.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Enter a valid email format (e.g., test@example.com) and an incorrect password
    - expect: Credentials are entered successfully
  3. Click the 'Sign in' button
    - expect: Error message is displayed indicating invalid credentials
    - expect: User remains on login page
    - expect: No page redirect occurs

#### 2.2. Test Login with Non-existent User Email

**File:** `tests/vwo_login/authentication.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Enter a non-existent email (e.g., nonexistentuser@example.com) and any password
    - expect: Email and password are entered
  3. Click the 'Sign in' button
    - expect: Appropriate error message is displayed
    - expect: User remains on login page

#### 2.3. Test Successful Login with Valid Credentials

**File:** `tests/vwo_login/authentication.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Enter valid email and password credentials
    - expect: Credentials are entered successfully
  3. Click the 'Sign in' button
    - expect: Loading indicator appears
    - expect: User is redirected to the dashboard
    - expect: Session is established

### 3. Password Management Tests

**Seed:** `tests/seed.spec.js`

#### 3.1. Test Toggle Password Visibility

**File:** `tests/vwo_login/password-management.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Enter a password in the password field
    - expect: Password is entered
    - expect: Password appears as dots/masked
  3. Click the 'Toggle password visibility' button (eye icon)
    - expect: Password becomes visible as plain text
    - expect: Eye icon changes to indicate visibility state
  4. Click the 'Toggle password visibility' button again
    - expect: Password is masked again as dots
    - expect: Eye icon reverts to original state

#### 3.2. Test Forgot Password Link Navigation

**File:** `tests/vwo_login/password-management.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Click the 'Forgot Password?' button
    - expect: User is navigated to the forgot password page
    - expect: Password reset form is displayed

#### 3.3. Test Password Field Character Input

**File:** `tests/vwo_login/password-management.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Click on the password field and enter special characters (!@#$%^&*)
    - expect: Special characters are accepted in password field
    - expect: Password is masked and displayed as dots

### 4. Remember Me Feature Tests

**Seed:** `tests/seed.spec.js`

#### 4.1. Test Remember Me Checkbox Toggle

**File:** `tests/vwo_login/remember-me.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: Remember me checkbox is visible and unchecked
  2. Click on the 'Remember me' checkbox
    - expect: Checkbox is now checked
    - expect: Visual indication shows checked state
  3. Click on the 'Remember me' checkbox again
    - expect: Checkbox is now unchecked

#### 4.2. Test Remember Me Persistence After Login

**File:** `tests/vwo_login/remember-me.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Check the 'Remember me' checkbox
    - expect: Checkbox is checked
  3. Enter valid email and password, then click 'Sign in'
    - expect: User is logged in successfully
  4. Log out from the application
    - expect: User is logged out
    - expect: Redirect to login page
  5. Return to the login page
    - expect: Email field should be pre-filled with previously logged-in email address (if remember me was enabled)

### 5. Alternative Login Methods Tests

**Seed:** `tests/seed.spec.js`

#### 5.1. Test Google Sign-In Button Presence and Functionality

**File:** `tests/vwo_login/alternative-methods.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: 'Sign in with Google' button is visible
  2. Click the 'Sign in with Google' button
    - expect: Google OAuth dialog or redirect is initiated
    - expect: User is directed to Google authentication flow

#### 5.2. Test SSO Sign-In Button Presence

**File:** `tests/vwo_login/alternative-methods.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: 'Sign in using SSO' button is visible
  2. Click the 'Sign in using SSO' button
    - expect: SSO authentication flow is initiated
    - expect: User is directed to SSO provider or input page

#### 5.3. Test Passkey Sign-In Button Presence

**File:** `tests/vwo_login/alternative-methods.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: 'Sign in with Passkey' button is visible
  2. Click the 'Sign in with Passkey' button
    - expect: Passkey authentication flow is initiated
    - expect: Passkey dialog or authentication prompt appears

### 6. UI Elements and Navigation Tests

**Seed:** `tests/seed.spec.js`

#### 6.1. Test Privacy Policy Link Navigation

**File:** `tests/vwo_login/ui-navigation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Scroll down to view the footer section with policy links
    - expect: Footer with 'Privacy policy' link is visible
  3. Click on the 'Privacy policy' link
    - expect: Privacy policy page opens in new tab or window
    - expect: URL points to VWO privacy policy page

#### 6.2. Test Terms Link Navigation

**File:** `tests/vwo_login/ui-navigation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Scroll down to view the footer section
    - expect: Footer with 'Terms' link is visible
  3. Click on the 'Terms' link
    - expect: Terms page opens in new tab or window
    - expect: URL points to VWO terms page

#### 6.3. Test Free Trial Link Navigation

**File:** `tests/vwo_login/ui-navigation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Scroll down to view the 'Start a FREE TRIAL' link
    - expect: 'Start a FREE TRIAL' link is visible with 'New to VWO?' text
  3. Click on the 'Start a FREE TRIAL' link
    - expect: Free trial page opens
    - expect: URL navigates to VWO free trial signup page

#### 6.4. Test VWO Logo Presence

**File:** `tests/vwo_login/ui-navigation.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: VWO logo is visible at the top of the form

### 7. Input Field Behavior Tests

**Seed:** `tests/seed.spec.js`

#### 7.1. Test Email Field Accepts Valid Input

**File:** `tests/vwo_login/input-behavior.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
    - expect: Email field has focus
  2. Clear the email field and type a valid email address
    - expect: Email is typed successfully
    - expect: Text appears in the email field

#### 7.2. Test Email Field Placeholder Text

**File:** `tests/vwo_login/input-behavior.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Observe the email field when empty
    - expect: Placeholder text 'Enter email ID' is visible in the email field
  3. Click in the email field and type an email
    - expect: Placeholder text disappears
    - expect: Email text is displayed

#### 7.3. Test Password Field Placeholder Text

**File:** `tests/vwo_login/input-behavior.spec.ts`

**Steps:**
  1. Navigate to https://app.vwo.com login page
    - expect: Login page is displayed
  2. Observe the password field when empty
    - expect: Placeholder text 'Enter password' is visible in the password field
  3. Click in the password field and type a password
    - expect: Placeholder text disappears
    - expect: Password is masked with dots
