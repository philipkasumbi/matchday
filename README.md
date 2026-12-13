# MatchDay ⚽

**Find your next opponent. Arrange your next match.**

MatchDay is a grassroots football matchmaking platform built to help football teams discover opponents, share their availability and arrange matches more easily.

The idea came from a common challenge in grassroots football: captains often spend time contacting different teams individually just to find an opponent for an upcoming matchday.

MatchDay provides a shared platform where teams can publish their availability, discover other teams and arrange fixtures without relying on endless phone calls and messages.

## Features

### Captain Accounts
- Captain registration and login.
- Secure password hashing.
- Individual captain accounts.

### Team Management
- Register and manage a football team.
- Display team information, including location, playing level and football format.
- Indicate whether the team has access to a home pitch.

### Availability Management
- Publish upcoming match availability.
- Specify match dates and pitch availability.
- Manage availability posts.

### Team Discovery
- Search for available teams.
- Filter teams by location and pitch availability.
- View individual team profiles.
- Explore teams' upcoming fixtures and previous games.

### Matchmaking
- Send match requests to other teams.
- View incoming and outgoing requests.
- Accept match requests.
- Automatically cancel competing pending requests when a match is accepted.
- Close availability posts once a match is confirmed.

### Fixtures and Match History
- View upcoming confirmed fixtures.
- Record match scores.
- View previously played matches.
- Track team performance through wins, draws and losses.

### Captain Dashboard
- View important team information.
- Access upcoming fixtures.
- Navigate to matchmaking, requests and match history.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Flask-SQLAlchemy | Database integration and ORM |
| SQLite | Database |
| Flask-Login | User authentication |
| HTML | Page structure |
| CSS | Styling and responsive layouts |
| JavaScript | Frontend interactions |
| Jinja2 | Dynamic HTML templates |

## Project Structure

The project is organized around a Flask application, with separate templates, static assets and database configuration.

```text
matchday/
│
├── app.py
├── models.py
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── home.html
│   ├── dashboard.html
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── instance/
│   └── matchday.db
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```


## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/philipkasumbi/matchday
cd matchday
```

### 2. Create a virtual environment

Windows:

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root.

Add your Flask secret key:

```env
SECRET_KEY=your-secret-key
```

Do not commit your `.env` file or expose your secret key publicly.

### 5. Run the application

Start the Flask application using your configured Flask entry point:

```bash
flask --app app run
```

Open the local development address displayed in your terminal in your browser.

## Application Workflow

The typical MatchDay workflow is:

1. A captain creates an account and registers their team.
2. The captain publishes an availability post.
3. Other captains search for available teams.
4. A captain sends a match request.
5. The team that published the availability accepts a request.
6. The fixture becomes confirmed.
7. After the match, the result is recorded.
8. Teams can view their previous games and performance records.

## Security

MatchDay uses password hashing for account credentials and Flask-Login for session-based authentication.

Environment variables are used to keep sensitive configuration outside the source code.

## Future Improvements

Potential areas for further development include:

- Production hosting and deployment.
- Dedicated mobile application.
- Password recovery.
- Improved notification system.
- Additional administrative tools.

## Project Motivation

MatchDay is designed to make grassroots football matchmaking easier, faster and more accessible.

Instead of captains individually contacting multiple teams to arrange a game, they can use one platform to discover opponents and organize fixtures.

**Built to connect grassroots football teams, one match at a time.**