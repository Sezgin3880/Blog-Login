# Blog with login (PHP and MySQL)

A small blog where users can sign up, log in and manage posts. I made it in 2023 as a school project during my MBO software development programme. It combines my earlier [Login](https://github.com/Sezgin3880/Login) and [Blog](https://github.com/Sezgin3880/Blog) projects.

## Features

- Sign up and log in. Passwords are hashed with bcrypt (`password_hash` and `password_verify`).
- The blog page is only visible after logging in.
- Create, read, edit and delete posts.
- Log out.

## Tech

PHP · MySQL (mysqli) · HTML · CSS

## Run it locally

You need PHP 7 or newer and MySQL or MariaDB, for example with XAMPP.

1. Clone the repo into your web server folder:
   ```bash
   git clone https://github.com/Sezgin3880/Blog-Login.git
   ```
2. Create two databases, `login` and `blog_posts`, and import `login.sql` into both. The login pages use the `users` table in `login`, the blog pages use the `blogs` table in `blog_posts`.
3. Check the database settings. They are in `config.php` and at the top of the blog pages (default: user `root`, no password).
4. Go to http://localhost/Blog-Login/ and register an account.

## Notes

This was a learning project and isn't meant for production. The database settings are hard-coded, several queries are built directly from user input instead of prepared statements, output isn't escaped, and not every page checks if you're logged in.
