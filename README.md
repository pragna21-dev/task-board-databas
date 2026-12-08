<b>Task Board Database</b>

<b>Project Description</b>
A MySQL database for a Task Board application that manages users, projects, tasks, tags, project members and comments.
<br><b>Q:</b>A team uses the Task Board. A user can be a member of many projects, and a project has many members. A project has many tasks. A task belongs to one project and can be assigned to one user. A task can have many tags, such as bug, feature or urgent. Users can comment on tasks.

<b>Database Tables</b>
users,
projects,
project_members,
tasks,
tags,
task_tags,
comments

<b>Relationships</b>
<b>Users and Projects: Many-to-Many</b>

Projects and Tasks: One-to-Many

Users and Tasks: One-to-Many

<b>Tasks and Tags: Many-to-Many</b>

Tasks and Comments: One-to-Many

Users and Comments: One-to-Many

<b>SQL Concepts Practised</b>

CREATE TABLE and constraints

Primary Keys and Foreign Keys

INSERT INTO

INNER JOIN and LEFT JOIN

GROUP BY and HAVING

Aggregate functions

Subqueries

NOT EXISTS and NOT IN
