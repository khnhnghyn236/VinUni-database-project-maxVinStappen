# Racing League Management System - RLMS


COMP3030 Databases and Database Systems - Final Group Project - Group: maxVinStappen

---

## 1. Brief Description

Our Racing League Management System (RLMS) aims to develop a database-driven web application for managing, inspecting data of a racing championship inspired by Formula 1. It records seasons, tracks, teams, drivers, contracts of drivers and teams, races and telemetry results, and applies constraints mirroring league rules in the database. The database also grant different roles for users with difference access priority to data.

> All data used in the database and the system are generated data and does not represent any real teams or drivers. This system is a generic system developed from our own requirements for the racing league and does not reflect any real data internal systems.


### Problem it solves

- **Problem 1 - Race results can change after penaltiess are recorded**: Drivers' finishing time and positions in a race can be affected by post-race penalties, disqualification by stewards ([Formula 1](https://www.formula1.com/en/latest/article/the-beginners-guide-to-f1-penalties.5lne3FfE8IXpGOagsmfq90)). Positions must always reflect the latest decisions. 
    
    **Solution:** Race results and penalties are stored in tables, a view calculates drivers' positions and points based on them, so every new penalty is reflected immediately. When results are finalized, a stored procedure copies the view's ouptput into a final result table, and a `TRIGGER` reject further change. 

    **Assumption:** After stewards finalized penalties and results, it cannot be change. In real life, appeals can happen and change the result even after it is finalized.


- **Problem 2 - No automated check for drivers' contract overlap:** A driver cannot have more than one team contract at a time, a SQL `CHECK` constraint can't solve this as it only applies constraint on a single row.

    **Solution:** Use `TRIGGER` to check if there exists an occuring contract of a driver before appending the new contract to `CONTRACT` table.

- **Problem 3 - Driver's penalty points system must be updated automatically after race ban and expiration:** Drivers can receive one-race ban when their penalty points exceed 12 points, and 12 points is removed from their license after the ban ([FIA](https://www.fia.com/sites/default/files/2026_f1_penalty_guidelines.pdf)). Penalty points also expires after 12 months. 

    **Solution:** Use `TRIGGER` to automatically check `SUM(penalty_points)` in `PENALTY` table, if it exceeds 12 points, ban the driver in the next race and clear all penalty points after the race. Use query to only select penalty records in the previous 12-months window. 

    **Assumption:** After a race ban, all penalty points of a player is cleared. In real life, they are only deducted by 12.


- **Problem 4 - Senstive data and changes are not controlled. User security information must be kept secured:** Contracts, finance records, penalty decisions are only visible to specific roles, not all users can see them. Login information like passwords or other sensitive information 

    **Solution:** Use `CREATE ROLE` and  `GRANT` to enforce access privilege to different user role. For sensitive information, use encryption (Hasing) to securely store them. 


**Goal:** design and implement a relational database and web interface that keeps these records consistent, automates the dependent calculations, and restricts each role to the data it needs.

---

## 2. Functional & Non-functional Requirements

### Functional requirements

| ID | Requirement | Main MySQL feature |
|----|-------------|--------------------|
| FR1 | Manage entities (add, edit, delete, search, filter, sort) for seasons, tracks, teams, drivers, staff, cars, races, sponsors and expenses using parameterised SQL. | Constraints, indexes |
| FR2 | Race results, qualifying results, driver and constructor standings are update automatically using the referenced F1 rules. | Trigger, stored procedure, window functions, views |
| FR3 | Admin can schedule races for a season, automatically reject two races on the same date or the same track twice in one season. | Unique constraints, validation procedure |
| FR4 | Admin can record driver contracts, reject overlapping contracts for one driver and more than the allowed race drivers per team per season. | Trigger, check constraints |
| FR5 | Stewards can record incidents and penalties. Final classification is recalculated, and a driver reaching the penalty-point limit within 12 months is flagged for a ban. | Transaction, stored procedure, view |
| FR6 | Provide monthly and annual report on team expsenes, driver standings, fastest laps, average pit-stop time per team, teammate performance. | GROUP BY, window functions, views |
| FR8 | User authentication with role-based access control, every change to results, penalties and contracts is written to an audit log. | Roles and GRANTs, audit trigger |
| FR9 | Web dashboard with charts for standings, revenue and performance statistics. | Views feeding the UI |

### Non-functional requirements

- **Access and Security:** grant access for users in MySQL, store hashed and encrypted passwords using MySQL functions, prepared statements everywhere to prevent SQL injection.
- **Data integrity:** normalized schema to 3NF, correct and comprehensive primary and foreign keys for each table, NOT NULL, CHECK and UNIQUE constraints, transactions for multi-step updates.
- **Performance:** indexing and partitioning of large tables (laps, pit stops); EXPLAIN plans and timings recorded before and after optimisation on generated data of at least several hundred thousand rows.
- **Auditability:** fix and immutable audit log of changes to sensitive tables.
- **Usability:** responsive web interface with filtering, sorting and clear error messages.
- **Reproducibility:** schema, sample data and seed scripts in the repository so results can be regenerated from a clean MySQL install.

### User roles and access

Access is enforced by MySQL accounts with GRANTs on tables and views, plus an application-level role stored in the user table. For row-level access, use filtered views or queries with user-specific id to select only rows that user are allowed to see (e.g.: Team A manager can only see sensitive records of Team A and not other teams)


| Data | Public user | Steward | Team manager | Admin |
|------|:-----------:|:-------:|:------------:|:-----:|
| Results, standings, calendar | Yes | Yes | Yes | Yes |
| Public performance stats | Yes | Yes | Yes | Yes |
| Detailed performance (laps, pit stops, car parts) | - | All teams | Own team | Yes |
| Incidents and penalties | Final penalties only | Create / edit | View own team | Yes |
| Contracts, finances, sponsors | - | - | Own team | Yes |
| Users, roles, audit log | - | - | - | Yes |


---

## 3. Planned Core Entities

Preliminary outline; to be refined and normalised to 3NF in the design document (ERD, DDL, indexes).

| Entity | Key attributes (preliminary) | Expected Relationships (Not finalized) |
|--------|------------------------------|---------------|
| Season | season_id, year, start_date, end_date | 1-N Race |
| Track | track_id, name, country, length_km, laps | 1-N Race |
| Team | team_id, name, base_country, founded_year | N-M Driver via Contract; 1-N Staff, 1-N Car |
| Driver | driver_id, name, nationality, date_of_birth, license_no | N-M Team; N-M Race |
| Contract | contract_id, driver_id, team_id, season_id, salary, start/end date | Associative Entity for Driver-Team |
| Staff (technician) | staff_id, team_id, name, role | N-1 Team |
| Car | car_id, team_id, season_id, chassis, engine_supplier | 1-N Race Result |
| Race | race_id, season_id, track_id, date, round_no | 1-N Result, Lap, Incident |
| Race Result | race_id, driver_id, car_id, grid_pos, final_pos, points, status | Associative Entity for Driver-Race |
| Lap  | race_id, driver_id, lap_no, lap_time, pit_duration | N-1 Race, Driver |
| Penalty | incident_id, race_id, driver_id, type, time_penalty, penalty_points | N-1 Race, Driver |
| Sponsor | sponsor_id, team_id, season_id, amount | N-M Team |
| Expense | expense_id, team_id, season_id, category, amount, date | N-1 Team |
| Ticket Sale | sale_id, race_id, tier, quantity, price, sale_date | N-1 Race |
| User | user_id, username, password_hash, role, team_id | Optional link to Team |
| Audit Log | log_id, user_id, table_name, action, old/new values, timestamp | Written by triggers |

---

## 🔧 Tech Stack

| Layer | Choice | Notes |
|-------|--------|-------|
| Database | MySQL 8.x | MySQL Workbench connected to Python scripts, run SQL queries directly in Python scripts |
| Back end | Python Flask | Prepared statements through the MySQL connector |
| Front end | HTML, CSS, JavaScript with a charting library | Dashboards and CRUD pages |
| Version control | GitHub (public repository) | Branch per feature, pull-request review |
| Testing | SQL test scripts, application tests | Constraint, trigger and role-permission tests |

---

## 4. Team Members and Roles

| Member | Primary role | Responsibilities |
|--------|--------------|------------------|
| Le Huy Tam | Database design lead | Design ERD from requirements, normalise schema to 3NF form, Write queries to create tables and constraints |
| Nguyen Hong Khanh | Database programming | Write main logic queries, create views, stored procedures, triggers, audit log |
| Nguyen Trong Nhan | Back end and security | Authentication, MySQL roles and grants, prepared statements to prevent SQL injection |
| Nguyen The Minh Duc | Design web application front end, testing, documentation | UI and charts, test plan, report and slides |

Everyone contributes to testing and documentation. Members can support each other with their primary role.

---

## 5. Expected Project Timeline

| Date (2026)   | Milestone                             | Planned activities                                                                                                    |    
|---------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Dec 13        | Team registration and topic selection | Propse ideas, create GitHub repository, add collaborators, submit README and link                                     |
| Dec 14-18     | Requirements and peer review          | Finalise requirements, review team's proposals, ask for feedback from Course Instructor and Teaching Assistants       |
| Dec 19-25     | Design document                       | Task division; Design ERD, 3NF normalisation, DDL scripts, indexes                                                    |
| Dec 22-26     | Implementation                        | Deploy schema, load sample data, views, procedures, triggers, roles and grants, web app                               |
| Dec 24-27     | Testing and tuning                    | Constraint and role tests, generated large dataset, EXPLAIN before/after, bug fixes                                   |
| Dec 27        | Final submission                      | Report (PDF), slides (PDF), documented code on GitHub                                                                 |
| Dec 28        | Final presentation                    | 10-15 minute demo: CRUD, reports, admin functions; Q&A                                                                |

---

## 📚 References

- ESPN. "How do F1 penalties work?" espn.com/racing/story/_/id/45508089
- Formula 1. "The beginner's guide to F1 penalties." formula1.com/en/latest/article/the-beginners-guide-to-f1-penalties.5lne3FfE8IXpGOagsmfq90
- Planet F1. "FIA data highlights frequency of controversial F1 penalties." planetf1.com
- Motorsport Magazine. "What is Formula 1's cost cap?" motorsportmagazine.com
- FIA. Cost Cap Administration. fia.com/node/43973
- Racing League Tools (overtake.gg/downloads/racing-league-tools.71004); Racey (g2.com/sellers/racey)
