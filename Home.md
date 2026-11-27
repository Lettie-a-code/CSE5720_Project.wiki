# Office of Student Leadership and Engagement OSLE Student Organization Events and Equipment Reservations System

## Overview

This project is a database-backed web application for managing room reservation and equipment checkout activities in a campus makerspace. It extends an earlier database project by connecting a revised PostgreSQL design to a backend API and a simple web interface.

The application is intended to demonstrate how database design, normalization, SQL, indexing, backend programming, and frontend development work together in a practical workflow.

## Project Goals

- Provide a useful equipment-related search or viewing workflow.
- Support at least one meaningful database write operation.
- Demonstrate functional dependencies, keys, normalization, and decomposition.
- Use constraints and indexes to support data integrity and query performance.
- Connect the frontend to the database through a backend API.
- Include testing evidence and reproducible setup instructions.

## Main Technologies

- PostgreSQL
- Node.js/Express or Python API
- Parameterized SQL
- HTML, CSS, and JavaScript or another simple frontend framework

## Repository Structure

```text
project2/
├── database/
│   ├── 01_schema.sql
│   ├── 02_seed.sql
│   ├── 03_indexes.sql
│   ├── 04_queries.sql
│   └── 05_tests.sql
├── backend/
├── frontend/
├── README.md
└── final-report.pdf
```

## Application Features

### Read and Search

The application will display records retrieved from the database and provide a search or filter control. It should handle loading, empty-result, and error states.

### Write and Confirmation

The application will collect the information needed for one database write operation, submit it through the backend API, and display a success message, resulting identifier, updated status, or meaningful error.

## Database Design

The database includes tables, primary keys, foreign keys, unique constraints, `NOT NULL` constraints, `CHECK` constraints, synthetic seed data, and indexes. The final design will document important functional dependencies, candidate keys, attribute closure, normalization, decomposition, and any limitations inherited from the earlier project.

## API Endpoints

The backend will provide at least:

- `GET` endpoint for retrieving or searching records.
- `POST` or `PATCH` endpoint for performing a meaningful write operation.

Additional endpoints may be added for summaries, reports, or history.

## Setup

Setup instructions will be added as the project is completed. They should explain how to:

1. Create the PostgreSQL database.
2. Run the schema, seed, index, and test scripts in the correct order.
3. Configure backend database connection settings.
4. Install project dependencies.
5. Start the backend server.
6. Open and use the frontend application.

## Testing

Testing will include database constraints, foreign-key violations, invalid input, no-match searches, index-plan evidence, successful API operations, missing input, database errors, and frontend loading, empty, success, and error states.

## Project Status

This repository is under development. Additional details about the database schema, endpoints, screenshots, testing results, limitations, and team contributions will be added as implementation progresses.

## Academic Context

This project was created for CSE 5720 Database Systems as an advanced continuation of a previous database project.

