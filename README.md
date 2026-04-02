A full-stack trading dashboard application built with Go (backend), React (frontend), and PostgreSQL (database), containerized with Docker.

Features

JWT Authentication: Secure login/registration system
Dashboard: Overview of trending stocks, top gainers, and top losers
Stock Search: Search for stocks by symbol or name
Historical Data: View price trends for the last 1 day, 1 week, 30 days, or 60 days
Interactive Charts: Visualize price movements with responsive charts
Price Tables: Detailed historical price data in tabular format
Market Data Pipeline: Backend automatically fetches and stores market data

Tech Stack

Backend: Go (Golang) with Gin framework
Frontend: React with Chart.js
Database: PostgreSQL
Containerization: Docker and Docker Compose

Architecture

Frontend (React) runs on Port 3000
Backend (Go) runs on Port 8080
PostgreSQL Database runs on Port 5432
Backend connects to Alpha Vantage API for market data

Quick Start

Prerequisites

Docker and Docker Compose installed on your machine

Running the Application

Navigate to the project directory
cd trading-dashboard
Start all services
docker-compose up --build
Wait for services to start
Access the application
Frontend: http://localhost:3000

Backend API: http://localhost:8080

Health Check: http://localhost:8080/health

First-time Use

Open http://localhost:3000
Click "Sign Up"
Enter name, email, and password (minimum 6 characters)
You will be logged in and redirected to the dashboard

API Endpoints

Authentication
POST /api/register - Register a new user
POST /api/login - Login and receive JWT token
GET /api/user - Get current user info (protected)

Market Data
GET /api/stocks/search?q=query - Search stocks (protected)
GET /api/stocks/:symbol - Get stock details (protected)
GET /api/stocks/:symbol/prices?days=30 - Get price history (protected)
GET /api/dashboard/summary - Get dashboard data (protected)

Database Schema

Users Table

id (primary key)
email (unique, not null)
password_hash (not null)
name (not null)
created_at (default current timestamp)
updated_at (default current timestamp)

Stocks Table

id (primary key)
symbol (unique, not null)
name (not null)
type (default 'stock')
exchange
sector
created_at
updated_at

Price History Table

id (primary key)
stock_id (foreign key referencing stocks)
date (not null)
open_price
high_price
low_price
close_price (not null)
volume
created_at
unique constraint on stock_id and date

Project Structure

trading-dashboard/
backend/
cmd/server/main.go
internal/database (connection and migrations)
internal/handlers (auth and market handlers)
internal/middleware
internal/models
internal/repository (user, stock, price)
internal/services (auth and market services)
Dockerfile
go.mod

frontend/
public/index.html
src/components (StockChart, PriceTable)
src/context (AuthContext)
src/pages (Login, Dashboard)
src/services (api)
App.js
index.js
index.css
Dockerfile
nginx.conf
package.json

docker-compose.yml
README.md

Configuration

Backend Environment Variables
DB_HOST (default: localhost)
DB_PORT (default: 5432)
DB_USER (default: postgres)
DB_PASSWORD (default: postgres)
DB_NAME (default: trading_db)
JWT_SECRET (default provided)
PORT (default: 8080)
ALPHA_VANTAGE_API_KEY (optional)

Frontend Environment Variables
REACT_APP_API_URL (default: http://localhost:8080/api
)

Market Data

By default, simulated market data is used

Generates realistic price movements
Creates 60 days of historical data
Updates periodically

Using Real Market Data

Get API key from Alpha Vantage
Add it to docker-compose.yml under backend environment
ALPHA_VANTAGE_API_KEY=your-api-key
Restart services

Note: Free tier limit is 5 API calls per minute and 500 per day

Development

Run Backend Locally
cd backend
go mod download
Set DB environment variables
go run cmd/server/main.go

Run Frontend Locally
cd frontend
npm install
npm start

Stopping the Application

docker-compose down

To remove database volume
docker-compose down -v
