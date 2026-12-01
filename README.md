# Web-Based Stage-Based Management System for Matatu Passengers

A web application that tells matatu passengers in Nairobi when the next matatu is likely to reach their stage. Commuters and stage marshals report departures, and the system turns those time-stamped reports into an estimated time of arrival (ETA) for the stages ahead. No GPS device is needed on the vehicles.

**Author:** Dramani Walter, Diploma in Business Information Technology, Strathmore University
**Contact:** walter.dramani@strathmore.edu
**Pilot routes:** Route 33 (CBD to Pipeline, 10 stages) and Route 111 (CBD to Ngong, 8 stages)

---

## 1. What it does

**Commuters (no account needed)**
- Choose a route and a stage, or search for a stage by name.
- See the ETA, a list of stages marked Arrived, Next or Upcoming, the queue at the stage, and recent departures.
- Tap one button to report that a matatu has just left their stage.
- Open a route details page with an ETA for every stage.
- If the network drops, the last known ETA stays on screen.

**Stage marshals (login)**
- Log an official departure.
- Save the number of matatus waiting in the queue.

**Administrators (login)**
- Review flagged reports and accept (override) or reject them.
- Analytics: valid trips, flagged reports, average travel time and a six-day trend chart.
- Upload past departures from a CSV or XLSX file.
- Manage routes, stages, their order and the travel times used to check reports.
- Change own username and password.

## 2. How the ETA is worked out

1. Find the nearest earlier stage that has a recent valid report (within 60 minutes).
2. Add up the leg times from that stage to your stage. A leg time is the average of the last 5 real travel times seen in the past 3 hours, or the baseline time set by the administrator when there is no data.
3. Subtract the minutes that have already passed since that report.

There is no vehicle ID, so the ETA is an **estimate**.

## 3. How false reports are handled

| Check | Rule |
|---|---|
| Duplicate | The same stage reported twice within 3 minutes is flagged. |
| Travel time too short | Faster than 40 percent of the baseline time from the previous stage is flagged. |
| Travel time too long | Longer than the longest believable time for that leg is flagged. |
| Spam | One report per 10 seconds from one browser. |
| Review | Flagged reports are not used for ETAs until an administrator overrides them. |

Commuter reports are anonymous: only a random token is stored, with no name or phone number.

## 4. Technology

| Part | Technology |
|---|---|
| Front end | HTML5, CSS3 (flexbox, media queries), plain JavaScript (fetch) |
| Back end | PHP 7.3 or newer (tested on 8.2 and 8.3), PDO with prepared statements |
| Database | MySQL or MariaDB, 8 InnoDB tables |
| Local server | XAMPP (Apache, MySQL, phpMyAdmin) |
| Tools | Visual Studio Code, Git and GitHub |

XLSX upload needs the PHP `zip` and `simplexml` extensions, which XAMPP has by default.

## 5. Folder structure

```
matatu-gui/
├── index.html            commuter dashboard
├── route.html            route details with ETA for every stage
├── login.html            staff login
├── marshal.html          marshal panel
├── analytics.html        admin analytics and flagged reports
├── admin-upload.html     admin CSV / XLSX upload
├── manage-routes.html    admin: routes, stages and travel times
├── profile.html          change username and password
├── css/style.css         styling for all pages
├── js/app.js             browser code, one section per page
├── images/logo.png
├── config/
│   ├── db.example.php    template for the database connection
│   └── db.php            your real connection (not on GitHub)
├── includes/
│   └── functions.php     shared logic: report checks, ETA, login checks
├── api/                  one PHP file per job
│   ├── routes.php, dashboard.php, route_eta.php      read data
│   ├── report.php                                    commuter report
│   ├── login.php, logout.php, me.php                 login and session
│   ├── marshal_log.php, queue_save.php               marshal actions
│   ├── flagged.php, override.php, reject.php         review reports
│   ├── analytics.php, upload.php, profile.php        admin tools
│   └── admin_routes.php, route_save.php, route_delete.php,
│       stage_save.php, stage_move.php, stage_delete.php   manage routes
├── database/
│   ├── schema.sql        creates the 8 tables
│   └── seed.sql          routes, stages and baseline travel times
├── tools/backup_database.bat   daily database backup (Windows)
└── create_admin.php      creates the first accounts (not on GitHub)
```

## 6. Run it on your computer (XAMPP)

1. Install XAMPP and start **Apache** and **MySQL**.
2. Put the project folder at `C:\xampp\htdocs\matatu-gui`.
3. Copy `config/db.example.php` to `config/db.php`. The XAMPP defaults (user `root`, empty password) work as they are.
4. Open `http://localhost/phpmyadmin`, go to **Import**, and import `database/schema.sql`, then `database/seed.sql`.
5. Create the first admin (see section 7).
6. Open `http://localhost/matatu-gui/index.html`.

## 7. Create the first accounts

Accounts are not stored in the repository. Make a password hash, then insert the user.

```
php -r "echo password_hash('YourStrongPassword', PASSWORD_DEFAULT);"
```

```sql
INSERT INTO user_account (username, password_hash, role)
VALUES ('admin', 'PASTE_THE_HASH_HERE', 'admin');
```

Use the role `marshal` for a marshal account. Change passwords from the Profile page after the first login.

## 8. Put it on the internet

GitHub only stores the code. A host with PHP and MySQL is needed.

1. Create a hosting account and a MySQL database. Note the host, database name, user and password.
2. In `database/schema.sql` delete the `CREATE DATABASE` and `USE` lines, and delete the `USE` line in `database/seed.sql`. Then import both in the host's phpMyAdmin.
3. Upload the project files into the web folder (`htdocs` or `public_html`).
4. Create `config/db.php` on the server with the host's database details.
5. Create the first admin (section 7) and never upload `create_admin.php` with default passwords.
6. Turn on HTTPS and test from a phone.

## 9. Security notes

- All queries use PDO prepared statements.
- Passwords are stored with `password_hash`.
- Every admin and marshal file checks the user's role on the server (`requireRole`), and the staff pages redirect visitors who are not logged in.
- The login is locked for one minute after five failed attempts.
- `config/db.php` and `create_admin.php` are listed in `.gitignore`. Never commit database passwords.
- The `.htaccess` files in `config`, `includes` and `database` block direct web access on Apache.

## 10. Backup

- **Code:** every push to GitHub.
- **Database:** `tools/backup_database.bat` creates a dated `.sql` file with `mysqldump` and removes copies older than 14 days. Schedule it daily with Windows Task Scheduler. Restore by importing the file in phpMyAdmin.

## 11. Testing

The system was checked with 39 test cases (49 automated steps): API tests with a Python client, browser tests with Playwright, and manual checks. The cases cover reporting, the three validation checks, ETA calculation, logins, access control, admin tools, uploads, security, performance and the phone layout. Details are in Chapter 5 of the project report.

## 12. Known limitations

- The ETA is an estimate because reports cannot be matched to one particular matatu.
- Stage names come from published route descriptions, and the baseline travel times are estimates. Replace them with field averages on the Manage routes page.
- A marshal can log a departure at any stage. The assigned stage is stored but not enforced.
- The ETA accuracy test over 30 trips and the SUS usability test are still to be done.
- No load test for many simultaneous users has been done.
- Only Chromium was used for browser tests.

## 13. Author and licence

Written by Dramani Walter as a final-year project at Strathmore University. All rights reserved unless the author states otherwise.