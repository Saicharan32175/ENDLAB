# Carrental Frontend

This project is a car rental application built using React. It allows users to log in, register, and access a dashboard for managing their rentals.

## Project Structure

```
carrental-frontend
├── Dockerfile
├── .dockerignore
├── package.json
├── public
│   └── index.html
├── src
│   ├── index.js
│   ├── App.js
│   ├── App.css
│   └── components
│       └── Navbar.jsx
└── README.md
```

## Getting Started

To get started with the project, follow these steps:

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd carrental-frontend
   ```

2. **Install dependencies:**
   ```
   npm install
   ```

3. **Run the application:**
   ```
   npm start
   ```

## Docker Setup

To build and run the application using Docker, follow these steps:

1. **Build the Docker image:**
   ```
   docker build -t carrental-frontend .
   ```

2. **Run the Docker container:**
   ```
   docker run -p 3000:3000 carrental-frontend
   ```

The application will be accessible at `http://localhost:3000`.

## Features

- User authentication (login and registration)
- Dashboard for managing car rentals
- Responsive design

## Technologies Used

- React
- Node.js
- Docker

## License

This project is licensed under the MIT License.