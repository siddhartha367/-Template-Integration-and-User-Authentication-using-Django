# Django Web Development: Template Integration & User Authentication (TASK-02)

## 📌 Project Overview
This project is a fully functional web dashboard built with Django. It features a completely integrated third-party HTML/CSS template (Fast Food Restaurant theme) alongside a robust, secure user authentication system utilizing Django's built-in frameworks. 

Developed as part of the IPSR Solutions Limited internship program.

## ✨ Key Features
* **Template Integration:** Seamlessly integrated a dynamic, multi-page HTML template into Django's architecture using a reusable `base`, `header`, and `footer` component system.
* **Static File Management:** Configured and served local CSS, JavaScript, fonts, and image assets natively through Django.
* **User Registration:** Secure account creation utilizing Django's `UserCreationForm` with built-in password hashing and validation.
* **Authentication System:** Fully functional Login and Logout workflows restricting access to authenticated users.
* **Dynamic UI Elements:** Navigation bars that adapt intelligently based on the user's authentication status (e.g., displaying "Hello, [Username]" and "Logout" only when signed in).
* **Messages Framework:** Implemented dynamic pop-up alerts (success, error, info) to provide clear feedback during user actions.

## 🛠️ Technology Stack
* **Backend:** Python, Django
* **Frontend:** HTML5, CSS3, JavaScript, Bootstrap
* **Database:** SQLite (Default Django configuration)

## 🚀 How to Run the Project

Follow these steps to run the project on your local machine:

**1. Extract the Project**
Unzip the provided submission folder and open your terminal.

**2. Navigate to the Project Directory**
Ensure your terminal is located inside the root project folder where the `manage.py` file is located:
```bash
cd myproject
```

**3. Set Up the Database**
Run the following commands to create the necessary tables for the authentication system:

```bash
python manage.py makemigrations
python manage.py migrate
```

**4. Start the Development Server**
Launch the Django server locally:

```bash
python manage.py runserver
```

**5. View the Application**
Open your web browser and navigate to: http://127.0.0.1:8000/


## 📁 Project Structure Highlights

myproject/settings.py - Core configurations including INSTALLED_APPS and Static routing.

dashboardapp/views.py - Contains the Python logic for the home, register, login, and logout workflows.

dashboardapp/urls.py - Application-level URL routing.

dashboardapp/templates/ - Contains the modular HTML files (header.html, footer.html, index.html, login.html, register.html).

static/ - Houses all CSS, JS, and image assets.

##👤 Author
Siddhartha Sanjai Data Science and Artificial Intelligence Intern
