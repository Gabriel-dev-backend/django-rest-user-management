# Django REST User Management

## Overview

User account management and API security project developed as part of Course 6 (APIs) of the Meta Back-End Developer Professional Certificate on Coursera.

The project focuses on implementing authentication, access control, and data validation using Django REST Framework to improve the security and integrity of the Little Lemon restaurant's rating system.

## Project Objectives

- Create a rating model using Django ORM.
- Implement data serialization and validation using Django REST Framework.
- Prevent duplicate ratings from the same user for the same menu item.
- Restrict rating values to a range between 0 and 5.
- Configure token-based and session-based authentication.
- Implement permission-based access control for API endpoints.
- Allow public access to retrieve ratings while requiring authentication to submit them.
- Configure Djoser and Django REST Framework's authtoken package.
- Create and manage users and authentication tokens through the Django administration panel.
- Test API endpoints, authentication, and validation using Insomnia.

## Technologies and Tools

- Python
- Django
- Django REST Framework (DRF)
- Django ORM
- Djoser
- DRF Authtoken
- SQLite
- Insomnia
- Visual Studio Code
- Git and GitHub

## Educational Context

- **Program:** Meta Back-End Developer Professional Certificate
- **Provider:** Meta
- **Platform:** Coursera
- **Course:** Course 6 – APIs
- **Project:** User Account Management
- **Application:** Little Lemon

## Learning Objectives

This project provides practical experience in REST API authentication, authorization, user account management, data serialization, input validation, database relationships, and backend application security.

## API Testing

The API was manually tested using Insomnia to verify:

- Public access to retrieve ratings.
- Authentication requirements for submitting ratings.
- Token-based authentication.
- Prevention of duplicate ratings.
- Validation of rating values between 0 and 5.

### Test 01: Create a rating with token authentication

**Objective:** Verify that an authenticated user can
successfully submit a rating for a menu item.

**Request:**

- Method: `POST`
- Endpoint: `/api/ratings`
- Authentication: Token Authentication
- Content-Type: `application/x-www-form-urlencoded`
- Authenticated User ID: 2

**Request Body:**

| Field | Value |
|---|---|
| menuitem_id | 3 |
| rating | 4 |

**Expected Status:** `201 Created`

**Actual Status:** `201 Created`

**Response:**

```json
{
    "user": 2,
    "menuitem_id": 3,
    "rating": 4
}
```

**Test Result:** Passed

**Conclusion:** The authenticated user successfully submitted
a rating for menu item 3 using token-based authentication.

### Test 02: Prevent duplicate ratings

**Objective:** Verify that a user cannot submit more than
one rating for the same menu item.

**Precondition:** The user has already submitted a rating
for menu item 3 in Test 01.

**Request Details:**

- Method: `POST`
- Endpoint: `/api/ratings`
- Authentication: Token Authentication
- Content-Type: `application/x-www-form-urlencoded`
- Authenticated User ID: 2

**Request Body:**

| Field | Value |
|---|---|
| menuitem_id | 3 |
| rating | 5 |

**Expected Status:** `400 Bad Request`

**Actual Status:** `400 Bad Request`

**Response Body:**

```json
{
    "non_field_errors": [
        "The fields user, menuitem_id must make a unique set."
    ]
}
```

**Test Result:** Passed

**Conclusion:** The API successfully prevented a duplicate
rating by enforcing the uniqueness of the user and
menu item combination using UniqueTogetherValidator.

### Test 03: Allow different users to rate the same menu item

**Objective:** Verify that different authenticated users can
submit ratings for the same menu item.

**Precondition:** User 2 has already submitted a rating
for menu item 3 in Test 01.

**Request Details:**

- Method: `POST`
- Endpoint: `/api/ratings`
- Authentication: Token Authentication
- Content-Type: `application/x-www-form-urlencoded`
- Authenticated User ID: 4

**Request Body:**

| Field | Value |
|---|---|
| menuitem_id | 3 |
| rating | 5 |

**Expected Status:** `201 Created`

**Actual Status:** `201 Created`

**Response Body:**

```json
{
    "user": 4,
    "menuitem_id": 3,
    "rating": 5
}
```

**Test Result:** Passed

**Conclusion:** The API successfully allowed a different
authenticated user to submit a rating for the same menu item
while maintaining the uniqueness of the user and menu item
combination.

### Test 04: Retrieve ratings without authentication

**Objective:** Verify that unauthenticated users can
retrieve all submitted ratings.

**Precondition:** Ratings have been successfully created
by users 2 and 4 in previous tests.

**Request Details:**

- Method: `GET`
- Endpoint: `/api/ratings`
- Authentication: None

**Request Body:** None

**Expected Status:** `200 OK`

**Actual Status:** `200 OK`

**Response Body:**

```json
[
    {
        "user": 2,
        "menuitem_id": 3,
        "rating": 4
    },
    {
        "user": 4,
        "menuitem_id": 3,
        "rating": 5
    }
]
```

**Test Result:** Passed

**Conclusion:** The API successfully retrieved all stored
ratings without requiring authentication, confirming
that public read access is correctly configured.

### Test Summary

| Test | Description | Expected Status | Actual Status | Result |
|---|---|---|---|---|
| 01 | Authenticated rating creation | 201 | 201 | Passed |
| 02 | Duplicate rating prevention | 400 | 400 | Passed |
| 03 | Rating creation by different users | 201 | 201 | Passed |
| 04 | Public rating retrieval | 200 | 200 | Passed |

All four manual API tests passed successfully.

## Project Status

Completed.