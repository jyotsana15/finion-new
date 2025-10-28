# Finion - AI Financial Assistant (Local Version)

This project is a locally runnable version of Finion, an AI-powered financial assistant. It consists of a React frontend and a Go backend that acts as a mock server, simulating the behavior of a sophisticated financial AI.

## Prerequisites

Before you begin, ensure you have the following installed:

- [Go](https://go.dev/doc/install) (version 1.23 or later)
- [Node.js](https://nodejs.org/en/download/) (version 18 or later)

## How to Run the Application

To run the application, you need to start both the backend and frontend servers in separate terminals.

### 1. Start the Backend Server

1.  Open a new terminal.
2.  Navigate to the backend directory:
    ```sh
    cd fi-mcp-dev
    ```
3.  Run the Go server:
    ```sh
    go run main.go
    ```
4.  The server will start on `http://localhost:8081`. Keep this terminal running.

### 2. Start the Frontend Server

1.  Open a **second** terminal.
2.  Navigate to the frontend directory:
    ```sh
    cd frontend
    ```
3.  Install the necessary dependencies:
    ```sh
    npm install
    ```
4.  Start the frontend development server:
    ```sh
    npm run dev
    ```
5.  The server will start on `http://localhost:5000`. Keep this terminal running.

## How to Use the Application

1.  Open your web browser and navigate to `http://localhost:5000`.
2.  You will be presented with a login screen. Use one of the following mock phone numbers to log in (the OTP can be any value):
    - `1010101010`
    - `1111111111`
    - `2222222222`
    - (See the `fi-mcp-dev/test_data_dir` for a full list of mock users)
3.  Once logged in, you can view the dashboard and interact with the AI chat.

### AI Chat Capabilities

The mock AI assistant can respond to the following queries:

- **"What is my financial status?"**: Get a summary of your net worth and credit score.
- **"Where can I invest next?"**: Receive a simple investment suggestion based on your current asset allocation.
- **"What is my net worth?"**: See a formatted JSON of your net worth data.
- **"Show me my transactions"**: See a formatted JSON of your bank transaction data.
- **"What is a SIP?"**: Get a definition of common financial terms like SIP, ELSS, and diversification.
