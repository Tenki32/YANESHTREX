# Overview

QuizPlatform is a web-based quiz application built with Flask that allows users to create, share, and take interactive quizzes. The platform features user authentication, quiz creation tools, a leaderboard system, and real-time quiz taking with timer functionality. Users can register accounts, create custom quizzes with multiple choice questions, take quizzes created by others, and track their performance through scoring and statistics.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Backend Framework
The application uses Flask as the web framework with a traditional MVC architecture. The backend handles user authentication, quiz management, scoring, and data persistence. Flask-Login provides session management and user authentication, while Flask-WTF handles form validation and CSRF protection.

## Database Layer
The application uses SQLAlchemy ORM with Flask-SQLAlchemy for database operations. The database schema includes:
- **User model**: Stores user credentials, statistics (total score, quizzes taken), and relationships to created quizzes and attempts
- **Quiz model**: Contains quiz metadata (title, description, time limits) and relationships to questions and attempts
- **Question model**: Stores question text, type (multiple choice/true-false), and point values
- **Answer model**: Contains answer options with correctness flags
- **QuizAttempt model**: Tracks user quiz attempts with scores and completion times
- **UserResponse model**: Records individual question responses for detailed analytics

The models use cascade deletion to maintain referential integrity when users or quizzes are deleted.

## Frontend Architecture
The frontend uses a template-based approach with Jinja2 templating engine. The application employs Bootstrap with a dark theme for consistent UI components and responsive design. JavaScript handles client-side functionality including:
- Real-time quiz timers with server synchronization
- Dynamic form handling for quiz creation
- Progress tracking during quiz attempts
- Interactive question navigation

## Authentication System
Flask-Login manages user sessions with password hashing via Werkzeug's security utilities. The system supports user registration, login/logout, and session persistence. Protected routes require authentication, with automatic redirects to login pages for unauthorized access.

## Form Handling
Flask-WTF provides form classes for user input validation:
- LoginForm and RegisterForm for authentication
- QuizForm with nested QuestionForm and AnswerForm for quiz creation
- Built-in CSRF protection and server-side validation

## Scoring and Leaderboard
The application tracks user performance through a scoring system that:
- Calculates quiz scores based on correct answers and question point values
- Maintains running totals of user scores and quiz completion counts
- Generates leaderboards ranking users by total points
- Provides average score calculations for performance metrics

# External Dependencies

## Frontend Libraries
- **Bootstrap CSS Framework**: Provides responsive UI components and dark theme styling
- **Font Awesome**: Supplies iconography throughout the application interface
- **Replit Bootstrap Theme**: Custom dark theme optimized for Replit environment

## Python Packages
- **Flask**: Core web framework for routing, templating, and request handling
- **Flask-SQLAlchemy**: Database ORM integration with SQLAlchemy
- **Flask-Login**: User session management and authentication
- **Flask-WTF**: Form handling, validation, and CSRF protection
- **WTForms**: Form field definitions and validation rules
- **Werkzeug**: WSGI utilities including password hashing and security middleware

## Database
The application expects a SQL database accessible via the `DATABASE_URL` environment variable. While the current implementation uses SQLAlchemy's generic interface, it's designed to work with PostgreSQL for production deployments.

## Environment Configuration
The application requires environment variables for:
- `SESSION_SECRET`: Flask session encryption key
- `DATABASE_URL`: Database connection string
- Optional production settings for WSGI deployment

## Development Tools
The application includes ProxyFix middleware for proper request handling behind reverse proxies, and comprehensive logging for debugging and monitoring in development environments.