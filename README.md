# Full Stack Bank Application

A full-stack digital wallet application built with Next.js, Node.js, TypeScript, and Docker.

## Features

- User authentication and registration
- Account balance management
- Transaction history
- Responsive design with mobile-first approach
- RESTful API with Swagger documentation
- Comprehensive test coverage (integration and E2E tests)

## Tech Stack

- **Frontend**: Next.js, React, TypeScript, Sass
- **Backend**: Node.js, Express.js, TypeScript
- **Database**: PostgreSQL with Sequelize ORM
- **Testing**: Mocha, Chai, Sinon (integration), Cypress (E2E)
- **Documentation**: Swagger UI
- **Containerization**: Docker, Docker Compose

## Prerequisites

- Git
- Docker
- Docker Compose (version 2.5.0 or higher)
- Node.js (version 16)
- Bash terminal

## Installation and Setup

1. Clone the repository and install dependencies:
```bash
npm install
```

2. Create environment variables (optional):
Create a `.env` file in the `app/` directory with the following variables:
```bash
DB_USER=postgres
DB_PASS=your_secure_password
JWT_SECRET=your_jwt_secret
```

3. Start the application containers:
```bash
npm run compose:up
```

This will start three containers:
- Frontend (port 3000)
- Backend (port 3001) 
- Database (port 3002)

4. Access the application at http://localhost:3000

5. To stop the containers:
```bash
npm run compose:down
```

## API Documentation

With the application running, access http://localhost:3001/docs to view the API documentation.

## Testing

### Integration Tests
Run backend integration tests with 100% coverage:
```bash
npm run test:integration
```

### E2E Tests
Run end-to-end tests with Cypress:
```bash
npm run test:e2e:open
```

Or run without GUI:
```bash
npm run test:e2e
```

### Run All Tests
```bash
npm run test
```

## Project Structure

```
├── app/
│   ├── backend/          # Node.js API server
│   ├── frontend/         # Next.js React application
│   └── docker-compose.yml
├── cypress/              # E2E tests
└── screenshots/          # Application screenshots
```