📋 Console To-Do List Manager
A simple, user-friendly command-line to-do list manager written in Python. Manage your tasks efficiently with persistent storage and an intuitive interface.
✨ Features

Add Tasks: Create new tasks with automatic timestamps
View Tasks: Display all tasks with their status and creation time
Mark Complete: Mark tasks as completed with visual indicators
Delete Tasks: Remove individual tasks from your list
Bulk Operations: Clear all completed tasks at once
Persistent Storage: Tasks are automatically saved to JSON file
User-Friendly Interface: Clean console interface with emojis and clear formatting

🚀 Installation
Prerequisites

Python 3.6 or higher

Setup

Clone this repository:

bashgit clone https://github.com/yourusername/todo-list-manager.git
cd todo-list-manager

(Optional) Create a virtual environment:

bashpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install dependencies:

bashpip install -r requirements.txt
🎯 Usage
Run the application:
bashpython todo_manager.py
Menu Options

View all tasks - Display your current task list
Add new task - Create a new task
Mark task as complete - Mark a task as done
Delete task - Remove a task permanently
Clear completed tasks - Remove all completed tasks
Exit - Close the application

Example Usage
🎯 TO-DO LIST MANAGER
==================================================
1. View all tasks
2. Add new task
3. Mark task as complete
4. Delete task
5. Clear completed tasks
6. Exit
--------------------------------------------------
Enter your choice (1-6): 2

📝 Enter task description: Buy groceries
✅ Task added: 'Buy groceries'
📁 File Structure
todo-list-manager/
├── todo_manager.py      # Main application file
├── todos.json          # Task storage file (created automatically)
├── README.md           # This file
├── requirements.txt    # Python dependencies
└── examples/           # Example files
    └── sample_todos.json
🔧 Configuration
The application automatically creates a todos.json file in the same directory to store your tasks. This file will persist your tasks between sessions.
Data Format
Tasks are stored in JSON format with the following structure:
json[
  {
    "id": 1,
    "description": "Sample task",
    "completed": false,
    "created_at": "2024-01-01 12:00:00"
  }
]
🤝 Contributing
Contributions are welcome! Here's how you can help:

Fork the repository
Create a feature branch (git checkout -b feature/amazing-feature)
Commit your changes (git commit -m 'Add some amazing feature')
Push to the branch (git push origin feature/amazing-feature)
Open a Pull Request

Development Setup

Clone the repository
Create a virtual environment
Install development dependencies
Make your changes
Test thoroughly

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.
🐛 Bug Reports
If you find a bug, please create an issue with:

A clear description of the problem
Steps to reproduce the bug
Your operating system and Python version
Any error messages

💡 Feature Requests
Have an idea for a new feature? Create an issue and describe:

The feature you'd like to see
Why it would be useful
How you think it should work

📊 Roadmap

 Priority levels for tasks
 Due dates and reminders
 Categories/tags for tasks
 Search functionality
 Export to different formats
 Web interface version

👨‍💻 Author
Created with ❤️ by Nirainjan C
🙏 Acknowledgments

Thanks to the Python community for excellent documentation
Inspired by simple, effective productivity tools