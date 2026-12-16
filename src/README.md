# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- View registered participants
- Teacher login and logout
- Sign up participants (teachers only)
- Unregister participants (teachers only)

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Run the application:

   ```
   python app.py
   ```

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| POST   | `/login`                                                          | Log in a teacher using a JSON username and password                |
| POST   | `/logout`                                                         | Log out the current teacher                                        |
| GET   | `/auth/status`                                                    | Report whether the current session is authenticated                |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up a student (teachers only)                                  |
| DELETE  | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teachers only)                        |

Teacher credentials are stored in `src/teachers.json`. The demo credentials are
`admin` / `admin` and should be replaced before deploying the application.

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
