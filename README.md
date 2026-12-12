
# Database Design and Development

### Oracle SQL | PL/SQL | C# LINQ | MongoDB | JavaScript

![Oracle](https://img.shields.io/badge/Oracle-Database-red)
![SQL](https://img.shields.io/badge/SQL-Database_Development-blue)
![PLSQL](https://img.shields.io/badge/PLSQL-Business_Logic-orange)
![CSharp](https://img.shields.io/badge/C%23-LINQ-purple)
![MongoDB](https://img.shields.io/badge/MongoDB-NoSQL-green)
![JavaScript](https://img.shields.io/badge/JavaScript-ES-yellow)

## Project Overview

A comprehensive database development project covering relational database design, advanced SQL queries, procedural database programming, business-rule enforcement, data integrity and NoSQL data processing.

The project demonstrates practical experience across multiple database technologies and programming paradigms.

| Category | Details |
|---|---|
| University | Massey University |
| Course | 158.337 Database Development |
| Year | 2026 |
| Project Type | Collaborative Academic Project |
| Role | Database Developer and Technical Contributor |
| Relational Database | Oracle Database |
| NoSQL Database | MongoDB |
| Languages | SQL, PL/SQL, C#, JavaScript |

## Project Architecture

```mermaid
flowchart TD
    A[Database Development] --> B[Relational Database]
    A --> C[NoSQL Database]
    B --> D[Database Design]
    B --> E[Oracle SQL]
    B --> F[PL/SQL]
    B --> G[C# LINQ]
    C --> H[MongoDB]
    H --> I[JavaScript]
    I --> J[Aggregation]
    I --> K[MapReduce]
    F --> L[Triggers]
    F --> M[Procedures]
    F --> N[Functions]
    F --> O[Cursors]
```

## Part A — Student Accommodation Database

Designed and implemented a relational database for managing student accommodation, administrative records, accommodation allocation, leases, invoices and inspections.

### Database Schema

The database consists of 12 relational tables.

| Table | Purpose |
|---|---|
| STAFF | Staff information |
| DEGREE_COURSE | Academic degree information |
| STUDENT | Student records |
| HALL | Accommodation hall information |
| FLAT | Student flat information |
| ROOM | Accommodation room records |
| FAMILY_MEMBER | Family member information |
| NEXT_OF_KIN | Emergency contact records |
| STUDIO_UNIT | Studio accommodation information |
| LEASE | Accommodation lease records |
| INVOICE | Financial and billing records |
| INSPECTION | Accommodation inspection records |

### Database Implementation

- Relational database modelling.
- Entity and relationship identification.
- Table and attribute definition.
- Primary and foreign keys.
- Referential integrity.
- Database constraints.
- Appropriate data type selection.
- SQL Data Definition Language (DDL).
- SQL Data Manipulation Language (DML).
- Database population using INSERT statements.

## Part B — University Database Development

Part B focuses on advanced database querying, procedural programming, business-rule enforcement and NoSQL operations.

## Section A — Advanced Oracle SQL

Developed eight SQL queries addressing university administration and academic reporting requirements.

| Query | Functionality |
|---|---|
| A1 | Retrieve faculty members and building locations |
| A2 | Retrieve distinct students enrolled in specified academic terms |
| A3 | Calculate building capacity with filtering and aggregation |
| A4 | Display supervisors and grouped student names |
| A5 | Identify students enrolled with at least 12 credit points |
| A6 | Analyse course schedules and teaching days |
| A7 | Identify faculty supervisors with the highest student count |
| A8 | Identify students with the highest total course credits |

### SQL Techniques

- Multi-table joins.
- Subqueries.
- Aggregate functions.
- GROUP BY and HAVING.
- DISTINCT.
- Conditional filtering.
- String manipulation.
- LISTAGG.
- Sorting and reporting.
- Handling tied maximum values.

## Section B — PL/SQL Programming

Implemented procedural database logic to enforce business requirements and automate database operations.

### 1. Enrolment Capacity Trigger

Prevents enrolments that exceed the maximum capacity of a course section.

### 2. Faculty Rank Restriction Trigger

Prevents the number of Full-ranked professors from exceeding the permitted limit of two.

### 3. Salary Increase Validation Trigger

Prevents faculty salary increases exceeding 4.5%.

### 4. Faculty Insertion Procedure

Automates faculty record creation and calculates the new salary as 7.5% below the average salary of existing faculty members with the same rank.

### 5. Cursor-Based Academic Report

Generates a report for 600-level MIS course sections, including course names, credit points and summary statistics.

### 6. Salary Formatting Function

Formats faculty salaries into a readable currency representation while accommodating changes to the underlying salary data type.

### PL/SQL Competencies

- Database triggers.
- Stored procedures.
- Stored functions.
- Cursors.
- Conditional statements.
- Variable declarations.
- Exception handling.
- Business-rule validation.
- Automated calculations.
- Database transaction testing.

## Section C — C# LINQ

Used Language Integrated Query (LINQ) to retrieve and analyse relational database information.

Five query operations were implemented:

- Retrieve faculty members earning at least $90,000.
- Identify 200-level MIS courses.
- Retrieve faculty members and their location details.
- Calculate the total number of rooms in each building.
- Calculate the number of students supervised by each faculty member.

### LINQ Competencies

- Data filtering.
- Data projection.
- Joining related data.
- Grouping and aggregation.
- Sorting query results.
- Relational data access using C#.

## Section D — MongoDB and JavaScript

Implemented NoSQL database operations using MongoDB and JavaScript.

### Features

- Document-based data storage.
- Collection population.
- Document insertion.
- Embedded arrays.
- Date and numeric data types.
- Document counting.
- MapReduce processing.
- Aggregation pipelines.
- Group-based statistical calculations.

### Data Analysis

Calculated average weight grouped by gender using two different MongoDB techniques:

1. MapReduce.
2. Aggregation pipelines.

This demonstrates alternative approaches to processing and aggregating document-based data.

## Database Testing and Validation

The project includes test scripts for database operations and business-rule validation.

Testing scenarios include:

- Valid student enrolment.
- Enrolment exceeding course capacity.
- Valid and invalid faculty rank changes.
- Salary increase restrictions.
- Faculty record insertion.
- Invalid faculty rank handling.
- Cursor-based reporting.
- Changes to course credit values.
- Salary formatting with different values.

Testing techniques include transaction control, savepoints, rollbacks and exception handling.

## Individual Contributions

Contributed extensively across both project parts and all four technical sections of Part B.

My contributions included:

- Relational database design and implementation.
- SQL table creation and data population.
- Advanced SQL query development.
- PL/SQL trigger development.
- Stored procedure and function development.
- Cursor-based reporting.
- C# LINQ query development.
- MongoDB and JavaScript operations.
- Database testing and debugging.
- Business-rule validation.
- Technical documentation.
- Supporting group members throughout development.
- Collaborative problem-solving and technical guidance.

## Technical Competencies Demonstrated

### Database Engineering

- Relational database design
- Database modelling
- Entity relationships
- Data integrity
- Referential integrity
- Database constraints
- Schema implementation

### Programming and Query Development

- Oracle SQL
- PL/SQL
- C#
- LINQ
- JavaScript
- MongoDB
- NoSQL databases

### Software Engineering

- Business requirements analysis
- Business-rule implementation
- Database testing
- Debugging
- Exception handling
- Transaction management
- Technical documentation
- Team collaboration
- Technical problem-solving

## Future Enhancements

- Database performance benchmarking.
- Indexing and query optimisation.
- Automated database regression testing.
- REST API integration.
- Role-based access control.
- Secure database connection management.
- Database migration automation.


## Project Visualisations

### Original Database Design — Entity Relationship Diagram

<img src="original-erd.png" width="100%">

The original student accommodation database design, illustrating 12 relational tables, attributes, Oracle data types, primary keys, foreign keys and relationship cardinalities.

[View full-resolution ERD](original-erd.png)


### Student Accommodation — Entity Relationship Diagram

```mermaid
erDiagram
    STAFF ||--o{ STUDENT : advises
    DEGREE_COURSE ||--o{ STUDENT : enrols
    STAFF ||--o| HALL : manages
    HALL o|--o{ ROOM : contains
    FLAT o|--o{ ROOM : contains
    STUDENT ||--o{ FAMILY_MEMBER : has
    STUDENT ||--o{ NEXT_OF_KIN : identifies
    STUDENT ||--o{ LEASE : holds
    ROOM o|--o{ LEASE : allocated
    STUDIO_UNIT o|--o{ LEASE : allocated
    LEASE ||--o{ INVOICE : generates
    STAFF ||--o{ INSPECTION : conducts
    FLAT o|--o{ INSPECTION : receives
    STUDIO_UNIT o|--o{ INSPECTION : receives
```

### Database Design Highlights

- 12 relational database tables.
- Primary and foreign key relationships.
- Referential integrity.
- UNIQUE, CHECK and NOT NULL constraints.
- Default values and business-rule enforcement.
- Exclusive accommodation allocation.
- Lease and invoice management.
- Accommodation inspection management.

### Business Rules

- A room belongs to either a hall or a flat.
- A lease applies to either a room or a studio unit.
- An inspection applies to either a flat or a studio unit.
- Each lease requires a minimum duration of three semesters.
- Each lease and semester combination has a unique invoice.
- Student flats contain four or five bedrooms.
```

## Acknowledgements

Completed as part of the Database Development course at Massey University.

This was a collaborative academic project involving database development, technical problem-solving and group contributions.

## Repository Purpose

This repository showcases my database development experience, technical contributions and understanding of relational and NoSQL database technologies.

Original submission files, database credentials, university connection information and confidential group materials are excluded from public distribution.

## Author

**Roqaiya Alimi**

Computer Science Graduate | Software Engineering Student

[GitHub](https://github.com/roqaiyaalimi) | [LinkedIn](https://www.linkedin.com/in/roqaiya-alimi-b9556a252)

*Engineering reliable solutions. Driving innovation. Pursuing excellence.*
