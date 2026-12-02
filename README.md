# Social Media Management System
- Developed using Python and Django.
- A web application for managing social media activities.
- [View Source Code](https://github.com/MounikaBV-GIT/social-media-management-system)

## Project Overview
A web-based social media application developed using Django that allows users to create profiles, share image posts, interact with other users, and explore content.

## Features
- User registration and login
- User profile management
- Upload and delete image posts
- Like posts
- Follow and unfollow users
- Home feed to view posts
- Explore and search functionality

## Technologies Used
- **Backend:** Python, Django
- **Frontend:** HTML, CSS, Bootstrap, Font Awesome
- **Database:** SQLite
- **Image Handling:** Pillow
- **Version Control:** Git and GitHub

## Project Structure
- `socialmedia/` — Django project configuration
- `userauth/` — Application logic and models
- `templates/` — HTML templates
- `static/` — CSS and other static assets
- `media/` — Uploaded images (not included in GitHub)
- `manage.py` — Django management utility

## Installation and Setup

1. Clone this repository.
2. Open a terminal in the project directory.
3. Create and activate a Python virtual environment.
4. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Apply database migrations:

   ```bash
   python manage.py migrate
   ```

6. Start the development server:

   ```bash
   python manage.py runserver
   ```

7. Open `http://127.0.0.1:8000/` in your browser.

## Note
This project is intended for learning and portfolio demonstration. Configure a secure Django secret key and appropriate production settings before deployment.
