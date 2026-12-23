# Student Management with Express and EJS

## Overview

This is a server-rendered student management application built with Node.js, Express, EJS, and MongoDB. It demonstrates a complete CRUD workflow without a separate frontend framework:

- Create a student
- View all students in a table
- Edit an existing student
- Delete a student

The Express server reads form submissions, communicates with MongoDB through Mongoose, and renders the EJS page for every response.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript runtime |
| Express | Web server and HTTP routing |
| EJS | Server-side HTML templates |
| Mongoose | MongoDB connection and document schema |
| MongoDB | Persistent database |
| HTML/CSS | User interface and styling |

## Features

- Server-side rendered student management page
- Table layout for viewing records
- Add and edit forms on the same page
- MongoDB persistence
- Simple Express routes for CRUD operations
- Static CSS loading through Express

## Project Structure

```text
student-management/
├── app.js
├── .env.example
├── .gitignore
├── package.json
├── public/
│   └── style.css
├── views/
│   └── index.ejs
└── README.md
```

### Folder and File Descriptions

- `app.js` - Starts Express, connects to MongoDB, defines the Mongoose model, and handles application routes.
- `.env.example` - Safe starter configuration; copy it to `.env` and adjust it for your MongoDB instance.
- `.gitignore` - Excludes local environment files, dependencies, and generated output from Git.
- `package.json` - Defines npm scripts and application dependencies.
- `views/index.ejs` - EJS template containing the form and student table.
- `public/style.css` - CSS served as a static asset.

## Student Data Model

Each student document contains the following fields:

| Field | Type | Example |
| --- | --- | --- |
| `name` | String | Deepak |
| `rollNo` | String | 101 |
| `course` | String | Computer Science |
| `age` | Number | 21 |

## How the Application Works

1. MongoDB starts and accepts connections.
2. `app.js` connects to MongoDB using Mongoose.
3. The Express server listens on port `3000`.
4. A request to `/` retrieves all student documents.
5. Express passes the documents to `index.ejs`.
6. EJS renders the form and a table row for each student.
7. Form submissions create or update documents.
8. Edit links reload the page with a selected student in edit mode.
9. Delete requests remove the document and redirect to `/`.

## Prerequisites

Install the following tools:

- Node.js 18 or newer
- npm, included with Node.js
- MongoDB, either installed locally or running in Docker

Check the installations:

```bash
node --version
npm --version
```

## Database Setup

The application reads `MONGO_URI` from `.env`. For a local MongoDB instance without authentication, copy `.env.example` to `.env`:

```bash
cp -n .env.example .env
```

For a local Docker-based setup, start MongoDB:

```bash
docker run --name student-management-mongo \
  -p 27017:27017 \
  -d mongo
```

The example connection points to the `studentdb` database on localhost. Update `MONGO_URI` in `.env` if your MongoDB host, port, authentication, or database differs. Do not commit `.env`.

## Run the Application

### 1. Open a terminal in the project root

Run the following commands from the directory containing this README and `package.json`.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the environment

If you have not already configured MongoDB:

```bash
cp -n .env.example .env
```

Edit `.env` if necessary. The required variable is `MONGO_URI`; `PORT` is optional and defaults to `3000`.

### 4. Start the server

```bash
npm start
```

### 5. Open the application

Visit:

```text
http://localhost:3000
```

## Available Routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | List students and open edit mode when an `edit` query parameter is supplied |
| POST | `/add` | Create a student |
| POST | `/update/:id` | Update a student |
| POST | `/delete/:id` | Delete a student |

## Troubleshooting

### MongoDB connection fails

- Confirm MongoDB is running.
- Confirm port `27017` is available.
- Confirm the username, password, database, and authentication source are correct.

### Port 3000 is already in use

Stop the process using port `3000`, or modify `app.listen(3000, ...)` in `app.js` to use an available port.

### The page does not load

Confirm the server output displays `http://localhost:3000`, then refresh the browser.

## Security Note

Local connection settings belong in `.env`, which is ignored by Git. Keep credentials out of source control and use a secrets manager or deployment environment variables outside local development.
