# ResRoom - Mobile App

This is the mobile client for the Room Reservation System, designed to provide students and staff with on-the-go access to room reservation and management. This project is built using **Flutter**.

## Tech Stack

* **Framework:** [Flutter](https://flutter.dev/)
* **Language:** Dart
* **Architecture:** (TBD)
* **State Management:** (TBD)

## Features

The mobile application mirrors the functionality of the web dashboard, tailored for a touch interface:

### Room Management
* **Room List:** Browse available rooms with pull-to-refresh functionality.
* **Advanced Filtering:** Filter rooms by **Capacity**, **Location**, or View Mode (Active vs. History).
* **Search:** Real-time search for rooms by name.
* **Admin Actions:** Create, Edit, and Soft-Delete rooms (Admin role required).

### Reservation System
* **Book a Room:** Complete reservation workflow with an intuitive date & time picker.
* **My Reservations:** View a list of upcoming, past, and pending reservations.
* **Status Tracking:** Visual badges for reservation statuses (**Pending**, **Approved**, **Rejected**, **Cancelled**).
* **Validation:** Client-side validation to ensure booking times are valid (e.g., End Time > Start Time).

### Core Functionality
* **Global Error Handling:** User-friendly toast notifications for network errors or server issues.
* **Secure Authentication:** Secure login flow for users and administrators.

## Getting Started

*This project is currently in the initialization phase. Standard Flutter setup instructions will be updated here once development begins.*

### Prerequisites
* [Flutter SDK](https://flutter.dev/docs/get-started/install)
* Android Studio or VS Code with Flutter extensions
* An Android Emulator or iOS Simulator

### Installation
```bash
# Clone the repository
git clone https://github.com/thoni08/2026-resroom-mobile.git

# Navigate to the project directory
cd 2026-resroom-mobile

# Install dependencies
flutter pub get

# Run the app
flutter run
```