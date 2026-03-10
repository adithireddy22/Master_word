# How to Run the MasterWord Project

This guide provides a quick overview of how to get the MasterWord application running.

## Server-side Authorization Setup

For detailed instructions on setting up the server-side authorization, including environment variables and steps to follow, please refer to the `README.md` and `.env.example` files located in the `auth_server` directory.

## Client-side Setup

To set up the client-side application, you will need to install dependencies and configure environment variables.

1.  **Navigate to the client_side directory:**
    ```bash
    cd client_side
    ```

2.  **Install Node.js dependencies:**
    ```bash
    npm install
    ```

3.  **Configure Environment Variables:**
    - Create a file named `.env` in the `client_side` directory.
    - Add the following variable to the `.env` file, replacing the placeholder value with your actual Google Client ID:
      ```
      VITE_GOOGLE_CLIENT_ID="YOUR_GOOGLE_CLIENT_ID"
      ```

4.  **Run the Client-side Development Server:**
    ```bash
    npm run dev
    ```
    The client-side development server will start.

## Accessing the Website

Once both the server-side and client-side applications are running, you can access the website by opening the following URL in your web browser:

http://localhost:5173
