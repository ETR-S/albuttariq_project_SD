# School Trip Seat Booking

## About
A Python booking rule engine for students and school trip organizers that validates bus seat capacity, the 3-day booking deadline, waiting list placement, and the 48-hour parental consent hold.

## How to use it
1. Import `can_book(booked_seats, days_before_trip)` and `booking_status(has_consent, hours_since_booking)` from `rules.py`.
2. Call `can_book` with the current booked seats and remaining days to get `"booked"`, `"waiting_list"`, or `"closed"`.
3. Call `booking_status` with parental consent status and elapsed hours to get `"confirmed"`, `"held"`, or `"cancelled"`.
4. Run pytest in the terminal to verify that all booking rule tests pass.


## How to add a change
1. Create a new branch from `main` using your name (for example, `feature-name`).
2. Commit your changes with a clear message and open a Pull Request using the repository template.
3. Request a teammate to review and approve your Pull Request before merging it into `main`.

## Team
- Sultan Ali Alshahrani ([@DevTuwaiq](https://github.com/DevTuwaiq)) — Product Owner
- Abdulrahman Mohammed Abdulmajeed ([@DE4TH3YE](https://github.com/DE4TH3YE)) — Software Developer
- Eyad Turki Alrabie ([@ETR-S](https://github.com/ETR-S)) — QA Engineer
- Abdulmohsen Saeed Alqahtani ([@Abdul-Mohsen-Dev](https://github.com/Abdul-Mohsen-Dev)) — QA Tester
