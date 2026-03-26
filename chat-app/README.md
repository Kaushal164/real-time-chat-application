# Django Real-Time Chat Application

A simple real-time chat application built with Django that allows users to create and join chat rooms for instant messaging.

## Features

- Create and join chat rooms
- Real-time messaging interface
- User-friendly web interface
- SQLite database for data persistence
- AJAX-powered message updates

## Tech Stack

- **Backend**: Django 6.0.3
- **Frontend**: HTML, CSS, JavaScript
- **Database**: SQLite
- **Styling**: Bootstrap (via CDN)

## Prerequisites

Before running this application, make sure you have the following installed:

- Python 3.8 or higher
- Django 6.0.3
- Git

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/django-chat-app.git
   cd django-chat-app
   ```

2. **Navigate to the Django project directory:**
   ```bash
   cd djangochat
   ```

3. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```

4. **Activate the virtual environment:**
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

5. **Install dependencies:**
   ```bash
   pip install django
   ```

6. **Run database migrations:**
   ```bash
   python manage.py migrate
   ```

7. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

8. **Open your browser and navigate to:**
   ```
   http://127.0.0.1:8000/
   ```

## Usage

1. **Home Page**: Enter your username and room name
2. **Create/Join Room**: Click "Enter Chatroom" to create a new room or join an existing one
3. **Chat Interface**: Start sending messages in real-time
4. **Switch Rooms**: Go back to home and enter a different room name

## Project Structure

```
djangochat/
├── db.sqlite3                    # SQLite database file
├── manage.py                     # Django management script
├── chat/                         # Main chat application
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py                 # Database models (Room, Message)
│   ├── tests.py
│   ├── urls.py                   # App-specific URL patterns
│   ├── views.py                  # View functions
│   ├── __pycache__/
│   └── migrations/               # Database migrations
│       ├── __init__.py
│       ├── 0001_initial.py
│       └── __pycache__/
├── djangochat/                   # Project settings
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py               # Django settings
│   ├── urls.py                   # Main URL configuration
│   ├── wsgi.py
│   └── __pycache__/
└── templates/                    # HTML templates
    ├── home.html                 # Home page template
    └── room.html                 # Chat room template
```

## How It Works

### Models
- **Room**: Represents chat rooms with a unique name
- **Message**: Stores individual messages with content, timestamp, user, and room association

### Views
- `home`: Renders the landing page
- `room`: Displays the chat interface for a specific room
- `checkview`: Validates room existence or creates new rooms
- `send`: Handles message submission
- `getMessages`: Provides JSON API for retrieving room messages

### Frontend
- Uses vanilla JavaScript for AJAX calls to fetch new messages
- Bootstrap for responsive styling
- Real-time updates through periodic polling

## API Endpoints

- `GET /` - Home page
- `GET /<room_name>/` - Chat room page
- `POST /checkview` - Check/create room
- `POST /send` - Send message
- `GET /getMessages/<room_name>/` - Get messages for a room

## Development

To contribute to this project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Future Enhancements

- WebSocket integration for true real-time messaging
- User authentication and registration
- Message history pagination
- File sharing capabilities
- Private messaging
- Room moderation features

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

If you encounter any issues or have questions, please open an issue on GitHub.