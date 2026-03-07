# Multi-Environment App

This project demonstrates a simple **ticket management application** built using **Flask, MongoDB, and Docker**.
The application is designed to run in **two different environments (Development and Production)** while sharing the same codebase.

Docker and Docker Compose are used to containerize the services and manage the communication between them.

---

## Project Overview

The system consists of:

* A **frontend service** for creating and viewing tickets
* A **development backend** service
* A **production backend** service
* A **MongoDB database** for storing ticket data

Each environment runs as a **separate container**, allowing the application to simulate real-world multi-environment deployments.

---

## Project Structure

```
multienv/
│
├── docker-compose.yml
│
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   │
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
│
├── frontend/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env
│
└── Screenshots/
    ├── dev_ticket_working.png
    └── prod_tickets_working.png
```

---

## Technologies Used

* Python
* Flask
* MongoDB
* Docker
* Docker Compose

---

## Running the Application

Make sure Docker is installed and running on your system.

Start all services using:

```
docker compose up
```

This command will build and start all containers defined in the Docker Compose configuration.

---

## Application URLs

After the containers start, the application can be accessed through the following URLs:

Frontend (Development View)

```
http://localhost:3000/dev
```

Development Backend API

```
http://localhost:3001/
```

Production Backend API

```
http://localhost:3002/
```

---

## Ticket Management

Users can create tickets through the frontend interface.

Each ticket contains:

* Title
* Description
* Timestamp

Tickets are stored in MongoDB and displayed under two sections:

* **Pending Tickets**
* **Completed Tickets**

This demonstrates how the same application behaves in different environments.

---

## Application Screenshots

### Development Environment

The screenshot below shows a ticket created in the **development environment**.

![Development Tickets](Screenshots/dev_ticket_working.png)

---

### Production Environment

The screenshot below shows the **production environment ticket view**.

![Production Tickets](Screenshots/prod_tickets_working.png)

---

## Environment Configuration

Separate `.env` files are used for each backend environment.

Example configuration:

Development backend:

```
PORT=3001
MONGO_URI=your_dev_mongodb_uri
```

Production backend:

```
PORT=3002
MONGO_URI=your_prod_mongodb_uri
```

---

## Notes

* Docker is used to containerize all services.
* Docker Compose manages multi-container orchestration.
* Separate development and production backends simulate real deployment environments.
* `.env` files store environment variables and should not be committed to version control in production projects.

---

## License

This project is created for educational purposes.
