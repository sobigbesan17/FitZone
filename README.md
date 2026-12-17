
# FitZone

**FitZone** is a desktop gym-management application built with Python, Tkinter, and SQLite. It provides members and gym staff with a complete workflow for registration, membership management, class bookings, BMI analysis, personalised meal plans, and fitness tracking.

<p align="center">
  <img src="assets/images/FitZone_Logo_Black.png" alt="FitZone logo" width="240">
</p>

## Preview

<p align="center">
  <img src="assets/images/fitzone-preview.png" alt="FitZone application preview" width="900">
</p>

The application opens as a polished 1200 × 800 desktop interface with a responsive navigation menu, gym-selection flow, member dashboard, and dedicated pages for the core features.

Key screens include:

- Gym and membership selection
- Secure login and password recovery
- Member profile management
- Fitness dashboard and BMI tracking
- Meal and workout recommendations
- Class scheduling and booking
- Gym reviews and team profiles

## Features

### Member experience

- Create and manage a member account
- Choose a gym location, membership duration, and package
- Upload a profile image
- Log in securely and reset a forgotten password
- View and update personal profile information

### Gym services

- Browse gym features and team members
- Search, book, and reserve fitness classes
- Detect class scheduling clashes
- View upcoming class schedules and reservations
- Submit and read gym reviews

### Health and planning

- Calculate BMI using metric or imperial units
- View BMI history and visual reports
- Generate personalised meal suggestions
- Generate personalised workout suggestions
- Create meal and workout plans

### Data and reporting

- Store application data in SQLite
- Automatically create the database and sample records at startup
- Generate charts with Matplotlib and SciPy
- Export/import support data through CSV files

## Technology

| Area | Technology |
| --- | --- |
| Interface | Python, Tkinter, Tkinter Ttk |
| Database | SQLite |
| Security | bcrypt |
| Data processing | Pandas, NumPy |
| Visualisation | Matplotlib, SciPy |
| Images | Pillow |
| Date controls | TkCalendar |
| Captcha | Captcha |

## Project structure

```text

FitZone/
│
├── README.md
├── requirements.txt
├── FitZone.db
├── dependency_scan.py
│
├── gym_run_page.py
│
├── Authentication/
│   ├── gym_login.py
│   ├── gym_account_verification.py
│   ├── gym_captcha_verification.py
│   ├── gym_email_verification.py
│   ├── gym_forgot_password.py
│   └── gym_set_new_password.py
│
├── Registration/
│   ├── gym_features_registration_page.py
│   ├── gym_user_details_registration_page.py
│   ├── gym_membership_duration_registration_page.py
│   ├── gym_membership_package_registration_page.py
│   ├── gym_payment_registration_page.py
│   └── gym_registration_success_page.py
│
├── Pages/
│   ├── gym_home_page.py
│   ├── gym_fitness_dashboard_page.py
│   ├── gym_select_your_gym_page.py
│   ├── gym_workouts_page.py
│   ├── gym_meal_page.py
│   ├── gym_reviews_page.py
│   ├── gym_view_the_gym_team.py
│   ├── gym_calculate_bmi_page.py
│   ├── gym_bmi_visualisation_report_page.py
│   ├── gym_booking_class_page.py
│   ├── gym_class_reservations_page.py
│   ├── gym_modify_classes_page.py
│   ├── gym_view_member_class_schedule_page.py
│   ├── gym_view_member_class_clashes_page.py
│   └── gym_user_update_profile_page.py
│
├── Algorithms/
│   ├── gym_meal_recommendation_algorithm.py
│   ├── gym_workout_recommendation_algorithm.py
│   ├── gym_personalised_meal_planner.py
│   └── gym_personalised_workout_planner.py
│
├── Core/
│   ├── gym_page_base.py
│   ├── gym_function_bank.py
│   ├── gym_header.py
│   ├── gym_footer.py
│   ├── gym_font.py
│   ├── gym_user_dropdown_menu.py
│   ├── gym_setup_database.py
│   └── gym_setup_sample_data.py
│
├── assets/
│   ├── images/
│   │   ├── Avatar.png
│   │   ├── FitZone_Logo_Black.png
│   │   ├── Fitzone_Logo.png
│   │   ├── Placeholder.png
│   │   └── fitzone-preview.png
│   │
│   └── fonts/
│       ├── Akt-VariableFont_wght.ttf
│       └── BebasNeue-Regular.ttf
│
├── data/
│   ├── exercises_data.csv
│   ├── meals_data.csv
│   └── workouts_data.csv
│
└── docs/
    ├── EducationalBMIInformation.txt
    ├── NEA Project (FitZone).pdf
    ├── gym_leaving_class.txt
    ├── home_page_description.txt
    └── password_reset_email.txt

```

> Some modules remain top-level in `FitZone/` by design: they use Tkinter callbacks and shared imports that allow the application to start from a single entry point.

## Requirements

- Windows 10 or later
- Python 3.10 or later
- Tkinter (included with standard Windows Python installations)

## Installation

1. Download or clone the repository.
2. Open a terminal in the repository root.
3. Create and activate a virtual environment:

```powershell
python -m venv .venv
source .venv/bin/activate
```

4. Install the dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r /workspaces/requirements.txt
```

## Run the application

From the repository root:

```powershell
python gym_run_page.py
```

The application will:

1. Create `FitZone.db` if it does not already exist.
2. Create the required tables.
3. Insert sample locations, packages, classes, meals, and workouts.
4. Open the FitZone home screen.

## Database

SQLite is used for local, persistent storage. The database is initialised by `gym_setup_database.py` and populated with sample data by `gym_setup_sample_data.py`.

Delete `FitZone.db` only if you want to reset all accounts and application data. The database will be recreated the next time the application starts.

## Development notes

- Launch the app from the repository root or directly from the `FitZone` directory.
- Keep image, font, CSV, database, and text resources beside or below their configured paths.
- Do not commit virtual environments or generated Python cache folders.
- A password reset email can require valid SMTP credentials in `gym_email_verification.py`.
