<div align="center">

# MERN Stack Application

**A web project with a planned MERN stack architecture.**

![Current implementation](https://img.shields.io/badge/current-HTML5-orange)
![MongoDB](https://img.shields.io/badge/planned-MongoDB-47A248?logo=mongodb&logoColor=white)
![Express.js](https://img.shields.io/badge/planned-Express.js-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/planned-React-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/planned-Node.js-339933?logo=nodedotjs&logoColor=white)

</div>

## Overview

This repository currently contains static HTML pages. The MongoDB, Express.js, React, and Node.js components are planned and have not yet been added.

## Table of Contents

- [Current Project Structure](#current-project-structure)
- [Planned MERN Structure](#planned-mern-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [License](#license)

## Current Project Structure

```text
.
└── html/
    ├── about.html
    ├── contact.html
    ├── home.html
    ├── list.html
    └── program.html
```

## Planned MERN Structure

The following is a suggested structure for adding the MERN application:

```text
.
├── client/                 # React frontend
│   └── package.json
├── server/                 # Express API and MongoDB integration
│   ├── .env                # Local environment variables (do not commit)
│   └── package.json
└── html/                   # Existing static HTML pages
```

## Prerequisites

- [Node.js](https://nodejs.org/) and npm
- MongoDB locally or a [MongoDB Atlas](https://www.mongodb.com/atlas) database

## Getting Started

After creating the `client/` and `server/` applications:

1. Install each application's dependencies:

   ```bash
   cd server
   npm install
   cd ../client
   npm install
   ```

2. Create `server/.env` and configure the server:

   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   ```

3. Start the server and client in separate terminals. These commands require matching `dev` scripts in each `package.json`:

   ```bash
   # Terminal 1
   cd server
   npm run dev
   ```

   ```bash
   # Terminal 2
   cd client
   npm run dev
   ```

## License

No license has been specified yet.
