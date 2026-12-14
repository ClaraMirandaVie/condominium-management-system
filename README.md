# Condominium Management System

### Simplifying residential management.

A full-stack web application designed to assist condominium staff with resident management, vehicle registration and access control administration.

The project combines web development, REST API integration and relational database management.

---

## Features

- Staff account registration.
- Staff login and credential validation.
- Resident registration.
- Resident information management.
- Vehicle and parking space registration.
- Resident data visualization through a structured table.
- Create, read, update and delete resident records.
- MySQL database integration.

---

## Technologies

![HTML5](https://img.shields.io/badge/HTML5-222222?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-222222?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-222222?style=flat-square&logo=javascript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-222222?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-222222?style=flat-square&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-222222?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-222222?style=flat-square&logo=git&logoColor=white)

---

## Architecture

The application follows a client-server architecture.

    Web Interface
         |
    JavaScript
         |
      REST API
         |
    Node.js + Express
         |
       MySQL

### Frontend

Built with HTML, CSS and JavaScript, providing interfaces for staff registration, login and resident management.

### Backend

Developed with Node.js and Express, handling HTTP requests, application logic and database operations.

### Database

MySQL provides persistent storage for staff accounts, resident information and vehicle records.

---

## REST API

| Method | Endpoint | Description |
|:---|:---|:---|
| POST | /porteiro/cadastrar | Register a staff account |
| POST | /logar | Validate staff credentials |
| POST | /morador/cadastrarMorador | Register a resident |
| GET | /morador/listar | Retrieve resident records |
| PUT | /morador/:id | Update resident information |
| DELETE | /morador/:id | Delete a resident |

The backend uses parameterized SQL queries for database operations.

---

## Database Structure

Database: condominio

### Resident Table — morador

| Field | Description |
|:---|:---|
| id | Unique resident identifier |
| nome | Full name |
| bloco | Residential block |
| email | Email address |
| senha | Password field |
| telefone | Phone number |
| placa | Vehicle license plate |
| cor_modelo | Vehicle color and model |
| vaga | Assigned parking space |

### Staff Table — porteiro

| Field | Description |
|:---|:---|
| id | Unique staff identifier |
| email | Email address |
| senha | Password field |

---

## Project Structure

    condominium-management-system/
    ├── index.html
    ├── login.html
    ├── cadastro.html
    ├── cadastroMorador.html
    ├── tabelaMoradores.html
    ├── cadastroMorador.js
    ├── cadastroPorteiro.js
    ├── loginPorteiro.js
    ├── tabela.js
    ├── script.js
    ├── style.css
    ├── server.js
    ├── dbd_config.js
    ├── condomio.sql
    ├── package.json
    ├── package-lock.json
    └── README.md

---

## Getting Started

### Prerequisites

- Node.js
- npm
- MySQL
- A local web development environment

### Database Setup

Review and correct the SQL syntax in condomio.sql before importing the database.

Remove the DROP DATABASE statement if an existing database must be preserved.

Ensure that the database schema matches the fields used by the backend.

Configure the database connection in dbd_config.js.

### Backend Setup

Install the project dependencies:

    npm install

Start the backend server:

    node server.js

The API is configured to run on:

    http://localhost:3500

### Frontend Setup

Open the HTML interface using a local development server, such as Live Server in Visual Studio Code.

Ensure that the backend and MySQL database are running before testing the application.

---

## User Interface

The visual identity was designed to prioritize simplicity, readability and usability in everyday condominium administration.

### Color Palette

| Color | HEX |
|:---|:---|
| Slate Blue | #647C90 |
| Off-White | #FCFAF0 |

### Design Principles

- Clear information hierarchy.
- Consistent interface elements.
- Readable resident records.
- Simple navigation.
- Organized forms and tables.

---

## Learning Objectives

This project was developed to strengthen practical skills in:

- Full-stack web development.
- JavaScript programming.
- REST API development.
- CRUD operations.
- Relational database management.
- SQL queries.
- Frontend and backend integration.
- Form handling.
- DOM manipulation.
- User interface design.

---

## Project Status

Academic project and learning archive.

The application demonstrates the foundations of full-stack development and residential data management.

Further improvements are required before production use.

## Future Improvements

- Implement secure password hashing.
- Introduce session-based or token-based authentication.
- Protect API endpoints with authorization.
- Move database credentials to environment variables.
- Improve database schema consistency.
- Separate frontend and backend files into dedicated directories.
- Enhance input validation and error handling.
- Implement visitor entry and exit logs.

---

## Academic Context

Developed as part of the Technical Diploma in Web Systems Development at SENAC.

