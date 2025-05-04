Ensure latest python and Django are installed.

System Setup:

Create an Ecommerce_db mysql database. The database will be controlled by the python scripts created in teh Django project, ecommerce
Start the MySQL database by running 'sudo service mysql start'
Check status of the mysql database running 'sudo service mysql status'
cd to ecommerce/
Migrate classes to create the Ecommerce_db database by performing the following: 5.1. python manage.py makemigrations 5.2. python manage.py migrate.
The Ecommerce_db should have database tables created by perfoming the above.
Run python manage.py runserver to start the E-Commerce Platform server.
A development container was created in .devcontainer/devcontainer.json with the following code. This was to connect the mysql-homebrew system to interface with the database.

{ "image": "mcr.microsoft.com/devcontainers/universal:2", "features": { "ghcr.io/devcontainers-extra/features/mysql-homebrew:1": {} }, "forwardPorts": [3307]