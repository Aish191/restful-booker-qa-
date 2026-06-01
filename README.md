# RESTFUL BOOKER API TESTING PROJECT

## Tester

Aishwarya Sawant

## Project Description

This project includes API testing of the Restful Booker application using Postman.

## Tools Used

* Postman
* GitHub

## Test Coverage

* Health Check
* Authentication
* Booking Retrieval
* Booking Creation
* Update (PUT/PATCH)
* Delete

## Total Test Cases

28

## Key Findings

* Missing input validation
* Incorrect status codes
* Authorization inconsistencies
* API design issues

## Known Issues

* DELETE returns 201 instead of 204
* Auth returns 200 for invalid credentials
* Invalid inputs accepted without validation

## How to Run

1. Import collection into Postman
2. Set environment variables (token, bookingId)
3. Run test cases in sequence
