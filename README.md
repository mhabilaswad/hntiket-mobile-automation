# HN Tiket - Mobile Automation Testing

## Overview

This repository contains an automated UI testing project for the HN Tiket Android application. It uses Appium and Java to automate user interactions and validate the application's core functionalities through predefined test scenarios.

The project focuses on functional testing of common user workflows, including authentication, navigation, movie and event browsing, ticket booking, and profile management.

## Testing Scope

The automation scripts cover the following functional test scenarios:

| Module | Test Scenarios |
|---|---|
| App Navigation | Application launch and homepage navigation |
| User Registration | Account registration using full name, phone number, and password |
| User Authentication | Login with valid and invalid credentials |
| Homepage | Scrolling and homepage interactions |
| Movie Browsing | Opening movie details and returning to the homepage |
| Event Browsing | Opening event details and returning to the homepage |
| Event Booking | Entering user information, selecting a payment method, and confirming a booking |
| User Profile | Accessing the user profile |
| Booking Management | Cancelling an existing booking |
| Logout | Ending the active user session |

## Technology Stack

- **Programming Language:** Java
- **Mobile Automation:** Appium
- **Browser and UI Automation Framework:** Selenium WebDriver
- **Android Automation:** AndroidDriver

## Project Structure

```text
hntiket-mobile-automation/
│
├── base.java       # Appium capabilities and driver configuration
├── basics.java     # Automated functional test scenarios
└── README.md
```

## Prerequisites

- Java Development Kit (JDK)
- Android Studio
- Android SDK
- Appium Server
- Appium Java Client
- Selenium WebDriver
- Android emulator or physical Android device
- HN Tiket Android application

## Test Execution

1. Set up the Java development environment.
2. Install and configure Appium Server.
3. Start an Android emulator or connect a physical device.
4. Configure the Appium capabilities and device information in `base.java`.
5. Ensure the HN Tiket application is installed on the device.
6. Execute the automation scripts from the Java development environment.

## Related Project

**HN Tiket Android Application:** [Link to the HN Tiket repository]

## Project Context

Developed as a university project for the Software Quality course, focusing on automated functional testing and mobile application quality assurance.
