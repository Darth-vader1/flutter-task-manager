Flutter Personal Task Manager Application
A mobile task management application built with Flutter that allows users to create, view, complete, and delete tasks with different priority levels.

Features
* Splash Screen: Welcome screen with app branding and loading indicator
* Task List View: Display all tasks in an organized card-based layout
* Add Tasks: Create new tasks with title, description, and priority level
* Task Details: View complete information about each task
* Mark Complete: Toggle task completion status with visual feedback
* Delete Tasks: Remove tasks with confirmation dialog
* Priority Levels: Categorize tasks as Low, Medium, or High priority
* Validation: Ensures task titles are not empty
* User Feedback: Snackbar messages for all user actions

Screenshots
Splash screen
![](C:\Users\HP\Documents\my_first_app\assets\screenshots\splash_screen.png)
The splash screen displays the app logo and name with a loading indicator before navigating to the home screen.

Home Screen (Empty State)
![](C:\Users\HP\Documents\my_first_app\assets\screenshots\home_empty.png)
When no tasks exist, the home screen displays a friendly message encouraging users to add their first task.
![](C:\Users\HP\Documents\my_first_app\assets\screenshots\home_with_tasks.png)
The home screen displays all tasks in cards with:
* Checkbox for completion status
* Task title and description
* Priority badge (color-coded)
* Delete button
* Add Task Screen


The add task screen includes:
![](C:\Users\HP\Documents\my_first_app\assets\screenshots\add_task.png)
* Title input field (required)
* Description text area (optional)
* Priority dropdown (Low, Medium, High)
* Save button


The task details screen shows:
![](C:\Users\HP\Documents\my_first_app\assets\screenshots\task_details.png)
* Task title with completion icon
* Priority badge
* Current status
* Full description

Technical Implementation
State Management
* Uses StatefulWidget and setState() for state management
* Tasks are stored in memory during runtime
* No persistent storage or backend services

Navigation
* Implements Flutter's Navigator class for screen transitions
* Uses MaterialPageRoute for pushing new screens
* Returns data from Add Task screen to Home Screen

Core Widgets Used
Scaffold: Page structure
AppBar: Navigation bar
ListView.builder: Scrollable task list
Card: Task item containers
FloatingActionButton: Add task button
TextFormField: Input fields
DropdownButtonFormField: Priority selection
AlertDialog: Delete confirmation
SnackBar: User feedback messages
Validation
* Task title validation (must not be empty)
* Form validation using GlobalKey<FormState>
* Visual error messages for invalid inputs


Prerequisites
Flutter SDK (version 3.0 or higher)
Dart SDK
Android Studio / VS Code with Flutter extensions
Android Emulator or iOS Simulator
Installation
Clone the repository:
bash
git clone https://github.com/yourusername/task-manager-flutter.git
cd task-manager-flutter
Install dependencies:
bash
flutter pub get
Run the application:
bash
flutter run

Usage Guide
Adding a Task
1. Tap the floating "+" button on the home screen
2. Enter a task title (required)
3. Optionally add a description
4. Select a priority level (Low, Medium, or High)
5. Tap "Save Task"

Viewing Task Details
1. Tap on any task card in the home screen
2. View complete task information including status and priority

Completing a Task
1. Tap the checkbox next to any task
2. The task will be marked as complete with a strikethrough effect

Deleting a Task
1. Tap the delete icon on any task card
2. Confirm deletion in the dialog
3. The task will be removed from the list
4. 
Assignment Requirements Fulfilled
✅ Screens: Splash, Home, Add Task, Task Details
✅ Features: Add, View, Complete, Delete tasks with confirmation
✅ UI Components: Scaffold, AppBar, ListView, Card, FloatingActionButton
✅ Navigation: Navigator class implementation
✅ State Management: StatefulWidget with setState()
✅ Validation: Title required, snackbar feedback, alert dialogs
✅ Constraints: No backend, no database, no authentication
✅ Documentation: README with screenshots

Code Quality
* Clean and organized code structure
* Proper widget composition
* Meaningful variable and function names
* Comments where necessary
* Form validation and error handling
* Responsive UI design


Author
OLUFEMI-ABIODUN GBOLAHAN EMMANUEL
THOMAS ADEWUMI UNIVERSITY
Mobile Engineering Course

License
This project is submitted as a university assignment and is for educational purposes only.

Acknowledgments
Flutter documentation
Material Design guidelines
Course instructor and teaching assistants
