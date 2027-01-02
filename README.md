# My Daily Tasks – Todo Application

A simple, beginner-friendly and responsive Todo Application developed using HTML and CSS.

This application provides a clean and organized interface for managing daily tasks. 
Users can view sample tasks, check task completion status, identify task priorities, 
and see their due dates.

---

## 1. Project Overview

**My Daily Tasks** is a single-page Todo Application created as part of a web development assignment 
from DigiSkills.pk.

The main objective of this project is to understand the fundamentals of HTML and CSS, including:

- Creating webpage structures using HTML.
- Designing forms and input fields.
- Using CSS to style webpage elements.
- Applying different colors to task priorities.
- Displaying completed tasks with a line-through effect.
- Making webpages responsive for desktop and mobile devices.

## 2. Features

The application includes the following features:

- **Task Title:** Input field for entering a task name.
- **Due Date:** Date input field for displaying the task deadline.
- **Task Priority:** Dropdown menu containing Low, Medium, and High priorities.
- **Add Task Button:** Button displayed for adding new tasks.
- **Task Filters:** All, Active, and Completed filter buttons.
- **Task Checkbox:** Checkbox displayed beside each task.
- **Edit Button:** Button displayed for editing a task.
- **Delete Button:** Button displayed for deleting a task.
- **Priority Labels:** Different colors for Low, Medium, and High priorities.
- **Completed Tasks:** Completed task titles are displayed with a line-through style.
- **Responsive Design:** Layout adjusts according to desktop, tablet, and mobile screen sizes.

## 3. Technologies Used

The following technologies are used in this project:

Technology & Purpose 

HTML5   Creating the webpage structure. 
CSS     Styling and designing the webpage, Media Queries | Making the webpage responsive.
Git     Version control and source code management
GitHub  Hosting and sharing the project repository 



**Note:** This project does not currently use JavaScript, databases, or backend technologies.

## 4. Project Folder Structure

The project is organized into the following files and folders:

todo_app/
│
├── index.html
│
├── style.css
│
├── README.md


### File Description

- `index.html` – Main HTML file containing the application structure.
- `style.css` – External CSS file containing all styling and responsive design rules.
- `README.md` – Project documentation and instructions.

## 5. Installation and Execution

Follow these steps to run the application on your computer.

**Step 1:** Download or clone the project repository from GitHub.

git clone https://github.com/YOUR-USERNAME/TodoApplication.git

**Step 2:** Open the downloaded project folder.

cd todo_app

**Step 3:** Open the `index.html` file in any modern web browser, such as Google Chrome, Microsoft Edge, or Firefox.

**Step 4:** The My Daily Tasks webpage will appear in your browser.

No additional software, packages, or dependencies are required to run this application.

## 7. How can be Used the Application for look & feel.

1. Open the `index.html` file in your browser. 
2. Enter a task title in the task input field.
3. Select a due date.
4. Choose a priority level: Low, Medium, or High.
5. View the Add Task button.
6. Use the checkboxes to identify completed sample tasks.
7. View the All, Active, and Completed filter buttons.
8. Use the Edit and Delete buttons displayed beside each task.

**Important:** The current version is a static HTML and CSS interface. The buttons and filters are visual elements only and do not perform actual task management operations.

## 8. Responsive Design

CSS Media Queries are used to make the application responsive.

The application supports:

- **Desktop:** Horizontal form layout and wider task cards.
- **Tablet:** Adjusted spacing and flexible task layout.
- **Mobile:** Vertically arranged form fields and stacked task information.

The following CSS breakpoints are used:


/* Tablet and smaller screens */
@media screen and (max-width: 768px) {
    /* Responsive tablet styling */
}

/* Mobile phones */
@media screen and (max-width: 480px) {
    /* Responsive mobile styling */
}


## 9. Current Limitations

This is an initial frontend-only version of the Todo Application.

The following functionalities are not implemented yet:

- Adding new tasks dynamically.
- Editing existing tasks.
- Deleting tasks.
- Filtering tasks by completion status.
- Saving tasks permanently.
- Storing task information in a database.

These limitations exist because JavaScript and backend technologies have not been included in the current version.

## 10. Future Improvements

The application can be improved in future versions by adding:

- JavaScript for interactive task management.
- Local Storage to save tasks in the browser.
- Functional Add, Edit, and Delete operations.
- Working All, Active, and Completed filters.
- Task search functionality.
- Task sorting by priority and due date.
- Database integration for permanent data storage.
- User registration and login functionality.

## 11. Version Information

**Current Version:** 1.0.0

**Project Status:** Initial frontend development completed.

**Development Stage:** HTML and CSS implementation.

## 12. Author

**Project Name:** My Daily Tasks – Todo Application

**Developed By:** Rasool Bux Talpur

**Purpose:** Web Development Learning Project / Academic Assignment

## 13. License

This project is created for educational and learning purposes.

You may use this project as a reference for learning HTML, CSS, responsive web design, and Git/GitHub fundamentals.

Unless a separate license is added to this repository, no specific open-source reuse license is granted.