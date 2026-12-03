# TaskFlow – MERN CI/CD Pipeline
A MERN Stack application demonstrating Continuous Integration and Continuous Deployment (CI/CD) using GitHub Actions, Render, and Vercel.

## 1. Project Overview
This project demonstrates how to implement an automated CI/CD pipeline for a MERN Stack application using a **Monorepo Architecture**.

The repository contains two independent applications:

- **Frontend:** React.js application built using Vite.
- **Backend:** Node.js and Express.js REST API connected to MongoDB Atlas.
GitHub Actions automates the testing and build processes. After successful CI checks, the backend is deployed to Render and the frontend is deployed to Vercel.

The primary objective is to understand how real-world software development teams automate code integration, testing, and application deployment.

## 2. Project Architecture
We use a Monorepo architecture, meaning both frontend and backend applications are maintained inside one GitHub repository.

**GitHub Repository:**

[https://github.com/Manvendrasingh1141/cicd_pipeline_01](https://github.com/Manvendrasingh1141/cicd_pipeline_01)

### Architecture Diagram

```
                  Developer
                     |
                     |
                Git Push
                     |
                     v
              GitHub Repository
                (Monorepo)
                     |
          +----------+----------+
          |                     |
          v                     v
    Frontend CI            Backend CI
    GitHub Actions         GitHub Actions
          |                     |
          v                     v
    Install Packages       Install Packages
          |                     |
          v                     v
    Run Frontend Tests     Run Backend Tests
          |                     |
          v                     v
    Build React App        Validate Backend
          |                     |
          v                     v
      Vercel              Render CI Checks
     Deployment                  |
                                 v
                          Backend Deployment

          Frontend Application
                  |
                  | REST API Requests
                  v
           Backend Application
                  |
                  v
             MongoDB Atlas
```

### Application Hosting

Component | Platform | Responsibility

Source Code | GitHub | Repository management

CI Automation | GitHub Actions | Automated testing and build

Frontend | Vercel | React application hosting

Backend | Render | Node.js API hosting

Database | MongoDB Atlas | Data storage

## 3. Repository Folder Structure
The project uses one GitHub repository with separate folders for frontend and backend.

```
cicd_pipeline_01/
│
├── client/
│   │
│   ├── public/
│   │
│   ├── src/
│   │   ├── test/
│   │   ├── App.jsx
│   │   ├── App.test.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── .gitignore
│
├── server/
│   │
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js
│   │   │
│   │   ├── models/
│   │   │   └── Task.js
│   │   │
│   │   ├── routes/
│   │   │   └── taskRoutes.js
│   │   │
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── tests/
│   │   └── health.test.js
│   │
│   ├── package.json
│   ├── package-lock.json
│   └── .gitignore
│
├── .github/
│   │
│   └── workflows/
│       ├── frontend-ci.yml
│       └── backend-ci.yml
│
├── .gitignore
└── README.md
```
**Explanation of important directories:**

- `client/`: Contains the complete React frontend application.
- `server/`: Contains the Express backend, REST APIs, database configuration, and backend tests.
- `server/src/config/`: Database connection configuration.
- `server/src/models/`: MongoDB models using Mongoose.
- `server/src/routes/`: REST API endpoints.
- `server/tests/`: Automated backend tests.
- `.github/workflows/`: GitHub Actions workflow configuration files.
Each application has its own `package.json` and `package-lock.json` because frontend and backend dependencies are managed independently.

## 4. Technology Stack

### Frontend

- React.js
- Vite
- JavaScript
- Vitest
- React Testing Library

### Backend

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- REST APIs
- CORS
- Helmet
- Vitest
- Supertest

### CI/CD and Deployment

- GitHub
- GitHub Actions
- YAML
- Render
- Vercel
- Node.js 26

## 5. Backend Implementation
The backend was developed using Node.js and Express.js.

The application includes REST API endpoints for task management.

HTTP Method | Endpoint | Functionality

GET | `/api/health` | Check backend health

GET | `/api/tasks` | Retrieve all tasks

POST | `/api/tasks` | Create a new task

PATCH | `/api/tasks/:id` | Update a task

DELETE | `/api/tasks/:id` | Delete a task

### Database Integration
MongoDB Atlas is used as the cloud database.

Mongoose manages database communication and defines the Task model.

The database connection string is provided through an environment variable rather than being hardcoded in the application.

### Separation of Application and Server
The backend uses two important files:

- `app.js`: Configures Express, middleware, routes, CORS, and error handling.
- `server.js`: Connects to MongoDB and starts the HTTP server.
This separation allows automated tests to import the Express application without starting a separate server.

## 6. GitHub Actions – Continuous Integration
GitHub Actions is used to automate the CI process.

We created two independent workflow files:

### A. Backend CI – `backend-ci.yml`
The backend workflow performs the following operations:

1. Checks out the repository code.
2. Sets up Node.js.
3. Installs backend dependencies using `npm ci`.
4. Executes automated backend tests using `npm test`.
5. Reports whether the backend tests passed or failed.
The workflow uses:

```
defaults:
  run:
    working-directory: server
```
This ensures all backend commands execute from the server directory.

It also uses:

```
cache-dependency-path: server/package-lock.json
```
This allows GitHub Actions to cache dependencies using the backend lockfile.

### B. Frontend CI – `frontend-ci.yml`
The frontend workflow performs:

1. Checks out the repository.
2. Sets up Node.js.
3. Installs dependencies using `npm ci`.
4. Runs frontend tests using `npm test`.
5. Builds the React application using `npm run build`.
The workflow uses:

```
defaults:
  run:
    working-directory: client
```
This ensures frontend commands execute from the client directory.

### Workflow Triggers
Both workflows are configured to run on:

- Push events targeting the `main` branch.
- Pull Requests targeting the `main` branch.
We initially chose to run both workflows without path filters so that Render can detect the relevant GitHub CI checks for the monorepo.

## 7. Automated Testing
Automated testing is an essential part of the CI/CD process.

### Backend Testing
The backend uses:

- Vitest for executing tests.
- Supertest for sending HTTP requests.
- MongoDB Memory Server for isolated database testing where required.
Example test:

```
import { describe, it, expect } from "vitest";
import request from "supertest";
import app from "../src/app.js";

describe("Backend API", () => {

    it("should return health status", async () => {

        const response = await request(app)
            .get("/api/health");

        expect(response.status).toBe(200);

        expect(response.body.status).toBe("ok");

    });

});
```

### Frontend Testing
The frontend uses Vitest and React Testing Library to verify React components and application behaviour.

The production build is validated using:

```
npm run build
```

## 8. Frontend Deployment – Vercel
The React frontend is deployed using Vercel.

**Production Frontend URL:**

[https://cicd-three-mu.vercel.app/](https://cicd-three-mu.vercel.app/)

### Deployment Configuration
The Vercel project is configured with the following settings:

Setting | Value

Project Name | taskflow-frontend

Root Directory | `client`

Framework | Vite

Build Command | `npm run build`

Output Directory | `dist`
The Vercel CLI is used to connect and deploy the frontend project.

Initial project setup:

```
cd client

npm install -g vercel@latest

vercel login

vercel
```
Production deployment:

```
vercel --prod
```

### Frontend Environment Variable
The following environment variable is configured in Vercel:

Variable | Value | Purpose

`VITE_API_URL` | `https://cicd-pipeline-01.onrender.com` | Connects React frontend to the backend API
The variable is accessed inside the React application using:

```
const API_URL = import.meta.env.VITE_API_URL;
```
**Important:** Vite environment variables prefixed with `VITE_` are included in the browser bundle. Therefore, they must never contain passwords, private API keys, or database credentials.

### Vercel CLI Project Configuration
After linking the project using Vercel CLI, the following file is generated locally:

```
client/.vercel/project.json
```
It contains:

```
{
  "projectId": "your_project_id",
  "orgId": "your_organization_id"
}
```
We extracted these two values for GitHub Actions configuration:

- `projectId` → `VERCEL_PROJECT_ID`
- `orgId` → `VERCEL_ORG_ID`
The `.vercel/` directory is excluded from Git tracking.

## 9. Backend Deployment – Render
The Express backend is deployed using Render.

**Production Backend URL:**

[https://cicd-pipeline-01.onrender.com](https://cicd-pipeline-01.onrender.com)

### Render Configuration

Setting | Value

Service Name | cicd-pipeline-01

Root Directory | `server`

Runtime | Node

Build Command | `npm ci`

Start Command | `npm start`

Health Check | `/api/health`

### Backend Environment Variables
The following variables are configured in Render:

Variable | Type | Purpose

`MONGODB_URI` | Secret | MongoDB Atlas connection string

`CLIENT_URL` | Config | Allowed frontend origins for CORS

`NODE_ENV` | Config | Sets production environment

`PORT` | Config / Platform-provided | Server port, when required
The actual database credentials are stored in Render and are not committed to GitHub.

### Render Automatic Deployment
We selected:

**Render → Settings → Build & Deploy → Auto-Deploy → After CI Checks Pass**

This allows Render to use GitHub Actions status checks as a deployment gate.

The backend is deployed after the required GitHub CI checks pass.

Therefore, we do not require a separate Render deployment hook for this configuration.

`RENDER_DEPLOY_HOOK_URL` is not used.

## 10. GitHub Actions Secrets Configuration
To enable Vercel deployment through GitHub Actions, we configured repository secrets.

Location:

`GitHub Repository → Settings → Secrets and variables → Actions`

The following three secrets are required:

Secret Name | Source | Purpose

`VERCEL_TOKEN` | Vercel Account Tokens | Authenticates GitHub Actions with Vercel

`VERCEL_ORG_ID` | `client/.vercel/project.json` | Identifies the Vercel organization or account

`VERCEL_PROJECT_ID` | `client/.vercel/project.json` | Identifies the frontend Vercel project

### Why are these secrets required?
**VERCEL_TOKEN:**

Authenticates the GitHub Actions runner so it can access Vercel and execute deployment commands.

**VERCEL_ORG_ID:**

Identifies the Vercel account or team associated with the project.

**VERCEL_PROJECT_ID:**

Identifies the specific frontend project where the production build must be deployed.

These values are accessed inside the frontend deployment workflow:

```
env:
  VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
  VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
  VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```
The Vercel deployment workflow uses these credentials with the Vercel CLI.

### Why don't we need RENDER_DEPLOY_HOOK_URL?
Render is configured to deploy after successful GitHub CI checks.

Therefore, Render handles the backend deployment through its native GitHub integration.

A separate deployment hook URL is unnecessary for our current architecture.

## 11. Complete CI/CD Workflow
The overall deployment process works as follows:

### Backend Workflow

```
Developer Pushes Code
         |
         v
GitHub Repository
         |
         v
Backend GitHub Actions
         |
         v
Checkout Repository
         |
         v
Setup Node.js
         |
         v
Install Dependencies
       (npm ci)
         |
         v
Run Backend Tests
       (npm test)
         |
         v
   Tests Successful?
      /       \
    No         Yes
    |           |
    v           v
 Stop       Render CI Check
                |
                v
         Backend Deployment
                |
                v
          Live REST API
```

### Frontend Workflow

```
Developer Pushes Code
         |
         v
GitHub Repository
         |
         v
Frontend GitHub Actions
         |
         v
Checkout Repository
         |
         v
Setup Node.js
         |
         v
Install Dependencies
       (npm ci)
         |
         v
Run Frontend Tests
       (npm test)
         |
         v
Build React Application
      (npm run build)
         |
         v
  Tests and Build Pass?
         |
         v
      Vercel CLI
         |
         v
   Pull Configuration
         |
         v
   Build Production App
         |
         v
   Deploy to Vercel
         |
         v
    Live Frontend
```
The frontend deployment job uses:

1. `vercel pull` to retrieve project and environment configuration.
2. `vercel build --prod` to create production build artifacts.
3. `vercel deploy --prebuilt --prod` to deploy the generated artifacts.
The deployment job is configured to run only after successful frontend CI checks and on pushes to `main`.

## 12. Issues Encountered and Their Resolutions
During implementation, we encountered several issues. These helped us understand the importance of configuration, automated testing, and deployment environments.

### Issue 1: CORS Policy Error
**Error:**

```
Access to fetch at 'https://cicd-pipeline-01.onrender.com/api/tasks'
from origin 'https://cicd-lk74stdzu-manvendrasingh1141s-projects.vercel.app'
has been blocked by CORS policy.
```
**Cause:**

The frontend was running on a Vercel deployment URL that was not included in the backend's allowed CORS origins.

Initially, we had configured the stable Vercel domain, but the browser was using a different deployment-specific preview URL.

**Resolution:**

Updated the `CLIENT_URL` environment variable in Render to include the required frontend origins.

Example:

```
CLIENT_URL=https://cicd-three-mu.vercel.app,https://cicd-lk74stdzu-manvendrasingh1141s-projects.vercel.app,http://localhost:5173
```
The backend CORS configuration parses comma-separated origins and checks whether the request origin is allowed.

### Issue 2: Mongoose Deprecation Warning
**Warning:**

```
[MONGOOSE] Warning:
The `new` option for findOneAndUpdate()
is deprecated.

Use returnDocument: 'after' instead.
```
**Cause:**

The backend used the deprecated option:

```
{ new: true, runValidators: true }
```
**Resolution:**

Replaced it with:

```
{
    returnDocument: "after",
    runValidators: true
}
```
This maintains the behaviour of returning the updated document while using the recommended Mongoose option.

### Issue 3: Backend GitHub Actions Failed
**Error:**

```
> npm test

> echo "Error: no test specified" && exit 1

Error: no test specified
```
**Cause:**

The backend `package.json` still contained the default npm test script generated during project initialization.

GitHub Actions was working correctly, but the test command was intentionally returning an error.

**Resolution:**

Installed testing dependencies:

```
npm install -D vitest supertest
```
Updated the backend package script:

```
"scripts": {
    "test": "vitest run"
}
```
Created an automated health-check test under:

```
server/tests/health.test.js
```
The test imports the Express application and verifies the `/api/health` endpoint.

The final step is to confirm that this corrected workflow passes in GitHub Actions.

### Issue 4: Understanding Render Deployment Hooks
Initially, we considered adding:

```
RENDER_DEPLOY_HOOK_URL
```
as a GitHub repository secret.

However, since Render was configured to deploy after successful GitHub CI checks, a separate deployment hook was unnecessary.

We retained the native Render deployment integration instead.

### Issue 5: Understanding Vercel Project Identifiers
We needed to configure the following GitHub secrets:

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`
We obtained the organization ID and project ID from:

```
client/.vercel/project.json
```
The Vercel token was generated from Vercel Account Settings → Tokens.

These credentials allow GitHub Actions to authenticate and deploy the frontend to the correct Vercel project.

## 13. Environment Variables Summary
For reference, the following environment variables are used throughout the project.

### Render

```
NODE_ENV=production

MONGODB_URI=your_mongodb_atlas_connection_string

CLIENT_URL=https://cicd-three-mu.vercel.app,http://localhost:5173
```
Add any additional preview origin that your backend must explicitly allow.

### Vercel

```
VITE_API_URL=https://cicd-pipeline-01.onrender.com
```

### GitHub Repository Secrets

```
VERCEL_TOKEN
VERCEL_ORG_ID
VERCEL_PROJECT_ID
```
Never commit real secret values to the GitHub repository.

## 14. Git Workflow
The repository is initialized only once, from the root directory.

Typical workflow:

```
git init -b main

git add .

git commit -m "Initial TaskFlow application"

git remote add origin YOUR_REPOSITORY_URL

git push -u origin main
```
For subsequent changes:

```
git add .

git commit -m "Describe your changes"

git push origin main
```
GitHub Actions detects the new commit and runs the configured workflows.

## 15. Deployment URLs

Component | Production URL

GitHub Repository | [https://github.com/Manvendrasingh1141/cicd_pipeline_01](https://github.com/Manvendrasingh1141/cicd_pipeline_01)

Frontend – Vercel | [https://cicd-three-mu.vercel.app/](https://cicd-three-mu.vercel.app/)

Backend – Render | [https://cicd-pipeline-01.onrender.com](https://cicd-pipeline-01.onrender.com)

Backend Health Check | [https://cicd-pipeline-01.onrender.com/api/health](https://cicd-pipeline-01.onrender.com/api/health)

## 16. Key Learnings
Through this project, we explored and implemented several practical software engineering concepts:

1. **Monorepo Architecture:** Maintaining frontend and backend applications within one repository.
2. **Git and GitHub:** Managing source code, commits, branches, and repository workflows.
3. **CI/CD Concepts:** Understanding Continuous Integration and Continuous Deployment.
4. **GitHub Actions:** Automating tests, builds, and deployment workflows using YAML.
5. **Automated Testing:** Using Vitest and Supertest to validate application functionality.
6. **Environment Variables:** Separating configuration and sensitive credentials.
7. **GitHub Secrets:** Securely passing deployment credentials to automated workflows.
8. **Frontend Deployment:** Hosting a React application using Vercel.
9. **Backend Deployment:** Hosting an Express API using Render.
10. **CORS Configuration:** Managing communication between independently hosted frontend and backend applications.
11. **Database Integration:** Connecting the backend to MongoDB Atlas.
12. **Deployment Automation:** Configuring deployments to depend on successful CI checks.

## 17. Conclusion
This project demonstrates the implementation of a CI/CD workflow for a MERN Stack application using a Monorepo architecture.

Instead of manually testing and deploying applications, GitHub Actions automates frontend and backend validation. The frontend is deployed to Vercel, while the backend is hosted on Render and uses MongoDB Atlas for database management.

The project also demonstrates how environment variables, GitHub Secrets, automated testing, CORS configuration, and deployment conditions work together in a practical development environment.

The main goal was not just to deploy a MERN application, but to understand how software engineering teams automate the journey from code development to production deployment.

**Future Improvements:**

- Docker containerization for frontend and backend.
- Security scanning using tools such as Snyk or Trivy.
- More comprehensive integration and end-to-end testing.
- Automated deployment rollback.
- AWS EC2 production deployment.
- Performance testing and monitoring.
- Blue-Green and Canary deployment strategies.