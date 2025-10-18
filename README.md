# Flutter Testing Lab - Round 3

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-23%2B-brightgreen?style=for-the-badge)
![Coverage](https://img.shields.io/badge/Coverage-90%25+-success?style=for-the-badge)

A comprehensive Flutter project demonstrating best practices in unit and widget testing. This repository contains three distinct widgets, each with deliberate bugs that have been identified, fixed, and covered with a full suite of tests.

## 🚀 Key Features

-   **Real-world Bug Fixes:** From silent errors to validation flaws.
-   **Comprehensive Testing:** Unit tests for logic, widget tests for UI.
-   **State Management:** Clean state handling with `CartController`.
-   **Clean Code:** Adherence to Flutter best practices.
-   **CI/CD Ready:** Clear testing strategy for automation.

## 🧩 Widgets Showcase

This project features three widgets, each in its own branch and with dedicated tests.

| Widget | Description | Location | Test Files |
| :--- | :--- | :--- | :--- |
| 🌤️ **Weather Display** | Fetches and displays weather data with error handling and unit conversion. | `lib/widgets/weather_display.dart` | `weather_display_widget_test.dart`<br>`weather_temp_converstion_test.dart` |
| 🛒 **Shopping Cart** | Manages items, quantities, and calculates totals with discounts. | `lib/widgets/shopping_cart.dart` | `shopping_cart_test.dart`<br>`cart_controller_test.dart` |
| 📝 **User Registration** | A form with robust validation for name, email, and password. | `lib/widgets/user_registration_form.dart` | `user_registration_form_test.dart`<br>`form_validation_test.dart` |

## 🧪 Testing Overview

Our testing strategy ensures code quality and reliability.

-   **Unit Tests:** Validate individual functions, calculations, and data transformations.
-   **Widget Tests:** Verify UI rendering, user interactions, and state changes.
-   **Edge Case Testing:** Covers nulls, invalid inputs, and boundary conditions.

### Test Coverage

| Widget | Widget Tests | Unit Tests | Total |
| :--- | :---: | :---: | :---: |
| 🌤️ Weather Display | 6 | 2 | **8** |
| 🛒 Shopping Cart | 3 | 3 | **6** |
| 📝 User Registration | 3 | 6 | **9** |
| **Total** | **12** | **11** | **23** |

## 🛠️ How to Run Tests

To run all tests in the project, execute the following command from the root directory:

```bash
flutter test
```

To get a detailed coverage report, run:

```bash
flutter test --coverage
```

## 🐛 Notable Bug Fixes

This project addresses several critical bugs:

1.  **Weather Widget:**
    -   **Critical:** Fixed a silent error in `catch` block that caused infinite loading.
    -   **High:** Implemented a proper error UI with a retry button.
    -   **Medium:** Removed duplicate `setState` calls to improve performance.

2.  **Shopping Cart:**
    -   **High:** Corrected a discount calculation error that showed wrong prices.
    -   **Medium:** Prevented negative quantities from being added to the cart.
    -   **Medium:** Fixed a memory leak by properly disposing the `CartController`.

3.  **Registration Form:**
    -   **High:** Strengthened password validation to enforce complexity rules.
    -   **High:** Added robust email format validation using regex.
    -   **Medium:** Implemented password matching to prevent submission mismatches.

## 📂 Project Structure

The project follows a standard Flutter layout:

```
.
├── lib
│   ├── helpers       # Controllers, validators, and business logic
│   ├── widgets       # The three main widgets
│   └── main.dart     # App entry point
├── test
│   ├── cart_controller_test.dart
│   ├── form_validation_test.dart
│   ├── shopping_cart_test.dart
│   ├── user_registration_form_test.dart
│   ├── weather_display_widget_test.dart
│   └── weather_temp_converstion_test.dart
├── pubspec.yaml      # Dependencies
└── README.md
```
