# Car dealership inventory management system

A Flask prototype for a small dealership. It includes inventory and sold tracking, customer records, staff tasks, notices, role-based access and an audit log.

This repository is a fork of [MathisLam's Car Dealership Inventory Management System](https://github.com/MathisLam/Car_dealership_inventory_management_system).

## Project layout

- [app.py](app.py) contains the application routes, SQLAlchemy models, authentication and database initialisation.
- [templates](templates) contains the inventory, customers, dashboard, login, notices and audit log views.
- [requirements.txt](requirements.txt) lists Flask, Flask-SQLAlchemy, Flask-Login and Werkzeug.

Use a disposable working copy and an empty development database to try the application. Review the database and account settings in `app.py` before starting it locally.
