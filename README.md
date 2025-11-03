
# Insurance Premium Calculator

## 📋 Project Overview
This is a simple web-based application that calculates monthly insurance premiums based on user inputs such as age, occupation, and death cover amount.

## ✨ Features
- Form inputs for Name, Date of Birth, Age Next Birthday, Occupation, and Death – Sum Insured
- Dynamic premium calculation using occupation rating factors
- Responsive and user-friendly layout

## 🛠️ Tech Stack
- HTML5
- CSS3
- JavaScript (Vanilla)

## 🚀 Setup Instructions
1. Download or clone the repository.
2. Open the file `insurance_premium_calculator_with_js.html` in any modern web browser.
3. Fill in the form fields and view the calculated monthly premium instantly.

## ✅ Assumptions
- All fields are mandatory.
- Age Next Birthday is manually entered by the user.
- Occupation rating factors are predefined and mapped in JavaScript.
- Premium is calculated using the formula:
  ```
  Premium = (Death Cover Amount × Occupation Rating Factor × Age) / 1000 × 12
  ```

## 🔮 Future Enhancements
- Add form validation and error messages
- Auto-calculate age from Date of Birth
- Backend integration with database
- Export premium summary as PDF
- Add unit tests and CI/CD pipeline

