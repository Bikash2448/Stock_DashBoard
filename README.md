📖 Description

A full-stack stock market dashboard with a Node.js authentication service and a FastAPI-based financial data service. The system provides secure user authentication and real-time market data integration using external financial APIs.

The project is structured using a microservice approach, separating authentication and financial data processing into independent services.

🏗 Architecture

Auth Service (Node.js + Express)
Handles JWT authentication (access & refresh tokens), OTP-based email login, cookies, and user management.

Market Data Service (FastAPI)
Integrates NSE and Yahoo Finance APIs to fetch and process real-time stock market data.

Frontend (React.js)
Displays dashboard data with secure API communication.

🔧 Tech Stack

Node.js, Express.js

FastAPI (Python)

MongoDB

JWT Authentication

React.js

External APIs (NSE, Yahoo Finance)

📂 Repositories

🔐 Auth Service: [Auth Repo Link]

📊 Market Data Service: [FastAPI Repo Link]

💻 Frontend: [Frontend Repo Link]

✨ Features

Secure JWT-based authentication (Access & Refresh Tokens)

OTP-based email login verification

Real-time stock market data integration

Structured API responses for frontend dashboard

Modular backend architecture
