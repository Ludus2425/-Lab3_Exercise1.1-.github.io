# Lab3_Excercise1 – Form Validator (index.html)

This page implements a simple sign-up form with real-time validation and clear UI feedback.

## 1. Get user input

The form collects four inputs:

- Username (input#username)
  - Type: text
  - Rule: 4–20 characters, alphanumeric only (regex: `^[a-zA-Z0-9]{4,20}$`)
  - Live validation: on `input`
  - Error container: `#usernameError`

- Email (input#email)
  - Type: email
  - Rule: Must match a basic email pattern (regex: `^[^\s@]+@[^\s@]+\.[^\s@]+$`)
  - Live validation: on `input`
  - Error container: `#emailError`

- Password (input#password)
  - Type: password
  - Rules:
    - At least 8 characters
    - Contains at least one uppercase letter
    - Contains at least one number
    - (regex: `^(?=.*[A-Z])(?=.*\d).{8,}$`)
  - Live validation: on `input`
  - Error container: `#passwordError`

- Confirm Password (input#confirmpassword)
  - Type: password
  - Rule: Must match `Password`
  - Live validation: on `input` and re-checked when `Password` changes
  - Error container: `#confirmpasswordError`

Validation helpers:
- `validateUsername(value)`
- `validateEmail(value)`
- `validatePassword(value)`
- `validatePasswordMatch(pass1, pass2)`

Form-level validation:
- `validateForm()` computes overall validity and enables/disables the submit button (`#submitBtn`). It returns a boolean.

## 2. Display

Visual and textual feedback during input and on submit:

- Field state
  - Adds `.valid` class (green border) when a field passes validation
  - Adds `.invalid` class (red border) when a field fails validation

- Error messages
  - Each field has a dedicated error `<div class="error-message" id="<field>Error">` below the input
  - `showError(fieldId, message)` sets the text and adds the `.show` class to make it visible
  - `clearError(fieldId)` clears the text and removes `.show`

- Submit button state
  - The submit button is disabled by default
  - `validateForm()` toggles `#submitBtn` based on combined validity of all fields

- On submit
  - The form prevents default submission
  - Re-validates all fields
    - If invalid: forces corresponding error messages to show
    - If valid: shows an alert "Form submitted successfully!"

## How to run

- Open `index.html` in a web browser.
- Type into each field to see real-time validation and error messages.
- The "Sign Up" button becomes enabled only when all inputs are valid.
