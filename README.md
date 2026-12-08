# Football Teams

A small PHP + MySQL app for running football teams: register an account, sign in, then create teams with a skill level and a game day, add players to each team, and edit or delete them. Written in 2023 as practice with plain PHP and PDO, without a framework.

## Features

- Registration and login backed by PHP sessions; every page behind the dashboard redirects to `login.php`
- Dashboard that lists all teams from MySQL
- Create, edit and delete teams
- Team details page with the player list and an add-player form
- Server-rendered HTML with plain CSS in `style/`

## Stack

- PHP, no framework, PDO for MySQL access
- MySQL: `students`, `teams` and `players`, with schema and sample rows in `c9maryamJG.sql`
- Session-based auth

## Run it locally

1. Import `c9maryamJG.sql` into MySQL. It creates the `students`, `teams` and `players` tables. The sample rows are anonymised: the student emails are `studentN@example.com` placeholders and every row uses the same test password hash, SHA-256 of `123456`.
2. Point `db.php` at your database: set `$servername`, `$username`, `$password` and `$dbname`.
3. Serve the folder with `php -S localhost:8000`, or copy it into XAMPP's `htdocs`.
4. Open `registration.php` to create an account, then `login.php`.

## What is notable

Team and player ids come from the query string and every query goes through prepared statements, so the CRUD routes do not build SQL from user input. The add-player path checks the team's current player count before inserting, which keeps a team's roster consistent.
