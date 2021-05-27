# Get started
Setup the development environment. this includes WSL2 for windows, python virtual environement, node js, and visual studio code
## Prepaid Windows
1) Install Wsl2
- how to: https://docs.microsoft.com/de-de/windows/wsl/install-win10

2) Install Visual Code
- how to: https://code.visualstudio.com/download

3) Install Node Js and npm
- Install it on wsl2.
- How to: https://docs.microsoft.com/de-de/windows/dev-environment/javascript/nodejs-on-wsl

4) Install Postgres on wsl
- Install it on wsl2
- How to: https://docs.microsoft.com/de-de/windows/wsl/tutorials/wsl-database#install-postgresql
- start postgre: sudo service postgresql start
- create a database. Tipe: create database forum_code49_database

## Set up the repository
1) Clone Repository into wsl Home
- How to: git clone git@github.com:Kode49/forum.git
2) Install Virtualenvironment
How:
- Go to the directory forum : cd forum
- open the repository on VScode: code .
- open a open in VScode (Terminal in Menubar)
- go to "backend" directory: cd backend
- install python3 (if not set) : sudo apt install python3 python3-venv
- install virtualenv : sudo apt install virtualenv python3-virtualenv
- generate python3 virtual environement for the project: python3 -m venv ./venv
3) Install requirement 
- Active virtualenvironement: source venv/bin/activate
- Install requirement: pip install -r requirements.txt
4)run the server
- Migrate the Database: python3 manage.py migrate
- Run the local development server: python manage.py runserver to see if it runs
- This user can be used to log into the Backend server: python manage.py createsuperuser
- Log in to the Backend at http://127.0.0.1:8000/admin 




