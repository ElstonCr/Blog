# Blog

![CI Status](https://github.com/ElstonCr/Blog/actions/workflows/ci.yml/badge.svg)

A Rails 8 blog application with articles and comments, user accounts with roles (via Devise), status-based visibility, and automatic comment moderation.

## Features

- Articles with title, body, and status (`public` / `private` / `archived`)
- Comments on articles, automatically moderated on submission
- User authentication with [Devise](https://github.com/heartcombo/devise) (sign in, sign out, password reset)
- Role-based access: `admin`, `author`, `reader` (new users default to `reader`)
- Bootstrap 5 UI with a navbar showing the signed-in user's username and role
- PostgreSQL database

## Requirements

- Ruby 3.4.13
- Rails 8.1
- PostgreSQL

## Setup

1. Clone the repository:
```bash
git clone https://github.com/ElstonCr/Blog.git
cd Blog
```

2. Install dependencies:
```bash
bundle install
```

3. Create a `.env` file in the project root:
```bash
# Database credentials
PSQL_USERNAME=your_username
PSQL_PASSWORD=your_password

# Admin user created by db:seed
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=secret123
ADMIN_NAME=admin
```

4. Set up the database:
```bash
bin/rails db:create
bin/rails db:migrate
bin/rails db:seed   # creates/updates the admin user from the ADMIN_* variables
```

## Running the Application

Start the Rails server:
```bash
bin/rails server
```

Visit `http://localhost:3000` and sign in with the admin credentials from your `.env`.

## Access Control

| Action                          | Who can do it      |
| ------------------------------- | ------------------ |
| View public articles & comments | Everyone           |
| Post a comment                  | Any signed-in user |
| Create / edit / delete articles | Admins             |
| Delete comments                 | Admins             |

Only articles with status `public` are listed and viewable. Comments are shown only when they are `public` **and** approved by moderation.

## Comment Moderation

Every new comment is scored by `CommentModerationService` (`app/services/comment_moderation_service.rb`) using keyword lists for spam and inappropriate language:

| Score | Status     | Shown on the article? |
| ----- | ---------- | --------------------- |
| 0     | `approved` | Yes                   |
| 0.5   | `flagged`  | No (needs review)     |
| 1.0   | `rejected` | No                    |

The status, reason, score, and timestamp are stored on the comment.

## Running Tests

Run all tests:
```bash
bin/rails test
```

Run a specific test file:
```bash
bin/rails test test/models/article_test.rb
```

Run tests matching a pattern:
```bash
bin/rails test -n "/validation/"
```

A coverage report is generated in `coverage/` by SimpleCov.

## Code Quality & Security

```bash
bin/rubocop          # Lint (rubocop-rails-omakase)
bin/brakeman         # Static security analysis
bin/importmap audit  # Check JavaScript dependencies
```

## CI/CD

GitHub Actions runs on every pull request and on pushes to `main`:
- Test suite (Ruby 3.3 and 3.4)
- RuboCop linting
- Brakeman security scan
- JavaScript dependency audit
