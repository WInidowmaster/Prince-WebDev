# MERN Stack Application

A web application built with the MERN stack:

- **MongoDB** — document database
- **Express.js** — backend web framework
- **React** — frontend UI library
- **Node.js** — JavaScript runtime

## Project Status

This repository currently contains static HTML pages in the `html/` directory. A React client and an Express/Node.js API have not yet been added.

## Suggested Structure

```text
client/       React frontend
server/       Express API and MongoDB connection
html/         Existing static HTML pages
```

## Prerequisites

- Node.js and npm
- MongoDB, locally or through MongoDB Atlas

## Getting Started

Once the `client/` and `server/` applications have been created:

1. Install dependencies in each application directory:

   ```bash
   cd server
   npm install
   cd ../client
   npm install
   ```

2. Configure the server's environment variables in `server/.env`:

   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   ```

3. Start the server and client using the development scripts defined in their respective `package.json` files. For example, if those scripts are configured:

   ```bash
   # Terminal 1
   cd server
   npm run dev

   # Terminal 2
   cd client
   npm run dev
   ```

## License

Add a license to this project if you plan to distribute or reuse it.
