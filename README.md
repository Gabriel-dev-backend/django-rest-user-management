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
- Pipenv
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

## Installation and Setup

### Prerequisites

Before running the project, ensure that the following tools are installed:

- Python 3.12
- Pip
- Pipenv
- Git
- Insomnia (optional, for manual API testing)

### 1. Clone the repository

```bash
git clone https://github.com/Gabriel-dev-backend/django-rest-user-management.git
cd django-rest-user-management
```

### 2. Install project dependencies

Install the dependencies defined in the `Pipfile.lock`:

```bash
pipenv sync
```

### 3. Activate the virtual environment

```bash
pipenv shell
```

### 4. Configure environment variables

Create a local `.env` file using the provided `.env.example` template:

```bash
cp .env.example .env
```

Update the environment variables with the appropriate values for your local development environment.

The `.env` file must not be committed to version control.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Create a superuser

Create an administrator account to access the Django administration panel:

```bash
python manage.py createsuperuser
```

Follow the instructions displayed in the terminal to configure the administrator account.

### 7. Start the development server

```bash
python manage.py runserver
```

The application will be available at:

```text
http://127.0.0.1:8000/
```

The ratings API can be accessed at:

```text
http://127.0.0.1:8000/api/ratings
```

The Django administration panel can be accessed at:

```text
http://127.0.0.1:8000/admin/
```

## API Endpoints

The API provides endpoints for retrieving and creating menu item ratings.

### Available Endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `GET` | `/api/ratings` | Retrieve all submitted ratings | Not required |
| `POST` | `/api/ratings` | Submit a new menu item rating | Required |

### Authentication Requirements

POST requests require authentication. Authentication tokens
can be generated through the Django administration panel.

Include the following header when submitting a rating:

```http
Authorization: Token <your_token>
```

### Request Fields

| Field | Data Type | Required | Description |
|---|---|---|---|
| `menuitem_id` | Integer | Yes | Identifier of the menu item being rated |
| `rating` | Integer | Yes | Rating value between 0 and 5 |
| `user` | Integer | No | User ID, defaults to the authenticated user |

### HTTP Status Codes

| Status Code | Description |
|---|---|
| `200 OK` | Ratings retrieved successfully |
| `201 Created` | Rating created successfully |
| `400 Bad Request` | Invalid request data or duplicate rating |
| `401 Unauthorized` | Missing or invalid authentication credentials |
| `403 Forbidden` | Permission denied or session authentication failure |
| `405 Method Not Allowed` | Unsupported HTTP method |

### API Testing

The API was manually tested using Insomnia to verify:

- Successful rating creation using token-based authentication.
- Prevention of duplicate ratings from the same user.
- Rating creation by different users for the same menu item.
- Public access to retrieve stored ratings.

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

## Future Improvements

- [ ] Extend manual API test coverage.
- [ ] Prevent rating user impersonation.
- [ ] Implement database-level uniqueness constraints.
- [ ] Implement database-level rating validation.
- [ ] Add automated API tests using Django REST Framework.
- [ ] Implement rating filtering and pagination.
- [ ] Add Swagger/OpenAPI documentation.
- [ ] Configure GitHub Actions for automated testing.

## Project Status

Completed.