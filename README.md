# School Trip Seat Booking

A small Python project that applies school-trip seat-booking rules, including the bus capacity, booking deadline, waiting list, and parental-consent time limit.

How to use it:

- `can_book(booked_seats, days_before_trip)` returns `"booked"`, `"waiting_list"`, or `"closed"`.
- `booking_status(has_consent, hours_since_booking)` returns `"confirmed"`, `"held"`, or `"cancelled"`.
- Import either function from `rules.py` and pass the current booking information. The rules allow bookings until three days before the trip, cap the bus at 45 seats, and hold bookings without consent for up to 48 hours.
- To run the example checks, install Python and pytest, then run `pytest -q` from the project folder.

How to add a change:

1. Update the relevant booking rule in `rules.py`.
2. Add or update a matching case in `test_rules.py` so the expected result is clear.
3. Run `pytest -q` and confirm the checks pass.

Team:

Owner: [@Sultan Alshahrani](https://github.com/DevTuwaiq)

Software Developer: [@ETR-S](https://github.com/ETR-S)

QA Tester: [@Abdul-Mohsen-Dev](https://github.com/Abdul-Mohsen-Dev)

QA Engineer: [@DE4TH3YE](https://github.com/DE4TH3YE)
