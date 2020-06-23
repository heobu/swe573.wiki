1. Clone the repository.
2. Checkout the "dev" branch.
3. Make sure to pull the latest updates.
4. Create a Python virtual environment for the project and activate it.
5. Install all the Python requirements with the following command:
     ```
     pip install -r requirements.txt
     ```
6. Create migrations and run them against the database.
     ```
     python manage.py makemigrations
     python manage.py migrate
     ```
7. Run the application with the following command in your local environment:
     ```
     python manage.py runserver
     ```