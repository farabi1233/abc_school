# School Management System

A Laravel web application for running the day-to-day administration of a
school — student registration, fee collection, staff records, exams and
results.

## Modules

**Students**
- Registration and student profiles
- Roll number assignment
- Registration, monthly and exam fee collection
- Per-student discounts

**Academic setup**
- Classes, academic years, groups and shifts
- Subjects and subject-to-class assignment
- Exam types and grading scales

**Exams & results**
- Mark entry per student, subject and exam
- Grade calculation against configurable mark ranges

**Employees**
- Staff registration and designations
- Attendance tracking
- Leave requests and leave purposes
- Salary records and monthly salary processing

**Accounts**
- Student fee ledgers
- Salary payments and other operating costs

**Front-end site**
- Public-facing pages with a manageable homepage slider

## Tech stack

- **Framework:** Laravel 6.x
- **Language:** PHP 7.2.5+ / 8.0
- **Database:** MySQL
- **Views:** Blade
- **Frontend:** Bootstrap, jQuery, AJAX

## Requirements

- PHP >= 7.2.5
- Composer
- MySQL
- Node.js and npm (for compiling assets)

## Installation

```bash
# 1. Clone and enter the project
git clone https://github.com/farabi1233/abc_school.git
cd abc_school

# 2. Install dependencies
composer install
npm install

# 3. Set up the environment
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=abc_school
DB_USERNAME=root
DB_PASSWORD=
```

Then run the migrations, build the assets and start the server:

```bash
php artisan migrate
npm run dev
php artisan serve
```

The application will be available at <http://127.0.0.1:8000>.

## Project structure

```
app/Http/Controllers/
├── Backend/
│   ├── Accounts/    # student fees, salaries, other costs
│   ├── Employee/    # registration, attendance, leave, salary
│   ├── Marks/       # mark entry and grading
│   ├── Setup/       # classes, years, groups, shifts, subjects, fees
│   └── Student/     # registration, roll numbers, fee collection
├── Frontend/        # public-facing pages
└── Admin/
```

## Licence

Released under the [MIT licence](https://opensource.org/licenses/MIT).
