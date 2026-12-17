# University Management System (MySQL)

## Project overview
A relational database prototype for managing university departments, students, instructors, courses and student course registrations.

## Requirements
- MySQL 8.0 or later
- MySQL Workbench or another MySQL client

## Files
- `sql/University_Management_System.sql` — schema, sample inserts, CRUD examples, joins, aggregations, filters and indexes.
- `diagrams/University_Management_System_ERD.png` — entity relationship diagram.
- `data/` — sample CSV data for each table.
- `documentation/` — project report, screenshot checklist and video presentation script.
- `screenshots/` — place your genuine screenshots of query execution here.

## Run the SQL script
1. Open MySQL Workbench and connect to your MySQL server.
2. Open `sql/University_Management_System.sql`.
3. Execute the script.
4. Inspect the tables and run the example queries.
5. Capture screenshots of your own execution results and save them in `screenshots/`.

The script creates a database named `UniversityDB`. For a fresh rerun, uncomment the `DROP DATABASE IF EXISTS UniversityDB;` line near the top of the SQL script. This deletes the existing database and its data, so only do this if you intend to reset it.

## Data model
- One department can have many students, instructors and courses.
- One instructor can teach many courses.
- Students and courses have a many-to-many relationship resolved by `Enrollments`.
- `Enrollments` uses a composite primary key (`student_id`, `course_id`) and stores the student's grade for that course.


