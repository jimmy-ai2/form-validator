# Client-Side Form Validator

A simple and responsive registration form with real-time validation.  
Built with **Vanilla JavaScript** to provide instant user feedback and improve form usability.

[Live Demo](https://jimmy-ai2.github.io/form-validator/)

## About

This project focuses on validating user input directly in the browser.  
It uses dynamic styling and validation logic to guide users and prevent incorrect form submissions.

### Snapshot

<img width="1323" height="825" alt="Form validator snap" src="https://github.com/user-attachments/assets/7f0e40ec-0321-4484-ae3f-b83ac21d44ff" />

## Features

- Validate required fields
- Email format validation using Regex
- Username and password length checks
- Password confirmation matching
- Real-time visual feedback (green = success, red = error)
- Custom error messages for each field
- Prevents submission until all inputs are valid
- Clean and responsive UI design

## Tech Stack

- **HTML5** – form structure
- **CSS3** – styling, Flexbox, and transitions
- **JavaScript (ES6)** – validation logic and DOM manipulation

## Validation Rules

- **Username**
  - Required
  - Must be 3–15 characters

- **Email**
  - Required
  - Must be a valid email format

- **Password**
  - Required
  - Must be 6–25 characters

- **Confirm Password**
  - Required
  - Must match the password

## How to Use

1.  **Clone the repository:**

    ```
    git clone https://github.com/jimmy-ai2/form-validator.git
    ```

2.  Open `index.html` in your browser

3.  Try submitting the form empty to see validation errors

4.  Fill in the fields correctly:
    - Valid inputs will turn **green**
    - Invalid inputs will turn **red**

5.  Form submits only when all inputs are valid

## Key Concepts

- **Form validation** using JavaScript
- **Regular Expressions (Regex)** for email checking
- **DOM manipulation** for dynamic feedback
- **Event handling** for form submission control

## Future Improvements

- Real-time validation while typing (input event)
- Show/hide password toggle
- Password strength indicator

## Author

Built as a project to practice **form validation**, **user feedback**, and **DOM manipulation** using JavaScript.
