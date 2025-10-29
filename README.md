# Credit Jambo Client Application

A React frontend and Node.js backend for customers to manage their savings accounts.

## Features

- User registration and login with device verification
- Deposit and withdraw funds
- View account balance and transaction history
- Secure authentication with JWT
- Responsive web interface

## Project Structure

```
client-app/
├── frontend/          # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── store/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── backend/           # Express API
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   ├── dtos/
│   │   ├── middlewares/
│   │   └── utils/
│   ├── tests/
│   └── package.json
├── .env.example       # Environment variables template
└── README.md
```

## Setup Instructions

### Prerequisites

- Node.js (v16 or higher)
- MongoDB
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd client-app/backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example`:
   ```bash
   cp ../.env.example .env
   ```

4. Update the `.env` file with your configuration.

5. Start the development server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd client-app/frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

## API Endpoints

- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/savings/balance` - Get account balance
- `POST /api/savings/deposit` - Deposit funds
- `POST /api/savings/withdraw` - Withdraw funds
- `GET /api/savings/transactions` - Get transaction history

## Technologies Used

- **Frontend:** React, Axios, React Router
- **Backend:** Node.js, Express, MongoDB, JWT, bcrypt
- **Security:** Helmet, Rate Limiting, Input Validation

## License

ISC