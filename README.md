# TradeNova

A full-stack stock market dashboard and paper-trading application built with React, Node.js, Express, and MongoDB. TradeNova provides a trading-platform-style interface for exploring market instruments, viewing portfolio data, and recording simulated buy/sell orders.

> **Project status:** Educational/demo project. This repository is not connected to a broker and does not execute real trades or handle real money.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [API Reference](#api-reference)
- [How It Works](#how-it-works)
- [Current Limitations](#current-limitations)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Overview

TradeNova is a learning-focused trading dashboard inspired by modern online brokerage platforms. It separates the public-facing website from the trading dashboard and backend API.

The application is organized into three main parts:

1. **Frontend** – Public website pages such as Home, About, Products, Pricing, Support, and Signup.
2. **Dashboard** – Trading interface for the watchlist, portfolio sections, orders, funds, and other dashboard views.
3. **Backend** – Express API that connects to MongoDB and provides endpoints for holdings, positions, and order records.

TradeNova is intended to demonstrate full-stack application structure, React routing, REST API communication, and database-backed order storage.

## Features

### Public Website
- Landing page with product and platform information.
- Separate About, Products, Pricing, Support, and Signup routes.
- Shared navigation and footer components.
- Client-side routing with React Router.

### Trading Dashboard
- Trading-platform-inspired dashboard layout.
- Watchlist interface with stock symbols and price visualizations.
- Dashboard sections for:
  - Summary
  - Orders
  - Holdings
  - Positions
  - Funds
  - Apps
- Buy-order interface for entering a symbol, quantity, and price.
- Chart visualizations using Chart.js and React Chart.js 2.

### Backend and Data
- REST API built with Express.
- MongoDB integration through Mongoose.
- Separate Mongoose models for holdings, positions, and orders.
- API endpoints to retrieve holdings and positions and save an order.

> Feature availability depends on the current implementation. See [Current Limitations](#current-limitations) for functionality that is not yet implemented as a complete production workflow.

## Technology Stack

| Layer | Technologies |
|---|---|
| Public frontend | React 18, React Router, Create React App |
| Trading dashboard | React 18, React Router, Material UI, Axios |
| Charts | Chart.js, React Chart.js 2 |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Middleware | CORS, Body Parser, dotenv |
| Development tools | npm, Nodemon, Git, GitHub |

## Project Structure

```text
TradeNova/
├── backend/
│   ├── model/
│   │   ├── HoldingsModel.js
│   │   ├── OrdersModel.js
│   │   └── PositionsModel.js
│   ├── schemas/
│   │   ├── HoldingsSchema.js
│   │   ├── OrdersSchema.js
│   │   └── PositionsSchema.js
│   ├── index.js
│   └── package.json
│
├── dashboard/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── data/
│   │   └── index.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── landing_page/
│   │   └── index.js
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) (LTS version recommended)
- npm (included with Node.js)
- [MongoDB](https://www.mongodb.com/) database — local MongoDB or MongoDB Atlas
- Git

Verify your installation:

```bash
node --version
npm --version
git --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/Pranav-Ambre/TradeNova.git
cd TradeNova
```

### 2. Install Dependencies

Install dependencies separately for each application.

**Backend**

```bash
cd backend
npm install
```

**Public frontend**

Open another terminal at the project root:

```bash
cd frontend
npm install
```

**Trading dashboard**

Open another terminal at the project root:

```bash
cd dashboard
npm install
```

## Environment Variables

Create a `.env` file inside the `backend/` directory:

```env
PORT=3002
MONGO_URL=your_mongodb_connection_string
```

Replace the MongoDB value with your own connection string.

For MongoDB Atlas, use the connection string provided by your Atlas cluster and replace the username, password, and database name as appropriate.

**Important:**
- Never commit `.env` files or database credentials.
- Add `.env` to `.gitignore`.
- Do not share database connection strings publicly.
- Ensure your database user has only the permissions required by the application.

## Running the Application

Run each part in a separate terminal.

### 1. Start the Backend

```bash
cd backend
npm start
```

The backend is configured to use port `3002` by default.

### 2. Start the Public Website

```bash
cd frontend
npm start
```

Create React App normally starts the public website at:

```text
http://localhost:3000
```

### 3. Start the Trading Dashboard

```bash
cd dashboard
npm start
```

If port `3000` is already occupied by the public website, Create React App will prompt to use another available port. Accept the prompt and open the URL shown in the terminal.

## API Reference

The backend currently exposes the following endpoints. The default backend base URL is `http://localhost:3002`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/allHoldings` | Returns all holding records from MongoDB. |
| `GET` | `/allPositions` | Returns all position records from MongoDB. |
| `POST` | `/newOrder` | Creates and saves an order record. |

### Create an Order

**Endpoint**

```http
POST /newOrder
```

**Request body**

```json
{
  "name": "RELIANCE",
  "qty": 1,
  "price": 2500,
  "mode": "BUY"
}
```

**Current response**

```text
Order saved!
```

The current implementation accepts `name`, `qty`, `price`, and `mode` in the request body and stores them as an order document.

> The current endpoint is a basic demonstration endpoint. It should not be treated as a validated or financially reliable order-execution service.

## How It Works

1. A user opens the public website or trading dashboard.
2. The React application renders the relevant page using client-side routing.
3. Dashboard components use HTTP requests to communicate with the Express backend.
4. The backend uses Mongoose models to read or write MongoDB documents.
5. The API returns the requested data to the frontend for display.

## Current Limitations

TradeNova is an evolving educational project. The current codebase should not be described as a production brokerage platform.

The following capabilities are not fully implemented in the current repository:

- Real broker integration or live order execution.
- Verified real-time market-data streaming.
- Complete user registration, login, and authorization flow.
- User-specific portfolio isolation and access control.
- Comprehensive order validation and business rules.
- Atomic balance, holdings, and transaction updates.
- Production-grade API error handling, logging, and monitoring.
- Automated backend test coverage and deployment configuration.

Some dashboard market data and watchlist values are local/static application data. Do not assume that displayed prices are live exchange prices.

## Security Notes

Before deploying this project for public use, address at least the following:

- Add authentication and authorization to protected API routes.
- Validate and sanitize every request body and query parameter.
- Restrict CORS to trusted frontend origins.
- Add rate limiting and security headers.
- Use HTTPS in deployed environments.
- Keep secrets in environment variables or a managed secret store.
- Add centralized error handling and structured logging.
- Use database indexes and appropriate access controls.
- Implement transaction-safe order and portfolio updates.
- Remove development-only configuration and hard-coded local API URLs.
- Add automated tests and deployment health checks.

**Do not use this project to place real trades or store real financial account credentials.**

## Roadmap

Potential improvements for future versions:

- [ ] Implement secure user authentication and session management.
- [ ] Add user-specific watchlists, holdings, and positions.
- [ ] Add request validation and consistent API response formats.
- [ ] Implement complete simulated buy/sell workflows.
- [ ] Update portfolio balances and holdings after each simulated order.
- [ ] Integrate a permitted market-data provider.
- [ ] Add search, filtering, and sorting to dashboard tables.
- [ ] Add transaction history and portfolio performance analytics.
- [ ] Add unit and integration tests.
- [ ] Prepare production deployment with environment-specific configuration.

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make your changes and test them locally.
4. Commit your changes:

   ```bash
   git add .
   git commit -m "Add: describe your changes"
   ```

5. Push your branch:

   ```bash
   git push origin feature/your-feature-name
   ```

6. Open a Pull Request describing the changes.

## License

No license file is currently specified in this repository. Unless a license is added, the project should be treated as all-rights-reserved by default. Add a `LICENSE` file if you intend to grant others permission to use, modify, and distribute the code.

---

<div align="center">

**TradeNova**  
A full-stack trading dashboard built for learning and experimentation.

Made by [Pranav Ambre](https://github.com/Pranav-Ambre)

</div>
