# Task: Containerization and CI/CD Pipeline Implementation Using GitHub Actions

## Objective

Containerize a React frontend and Spring Boot backend, implement independent CI/CD pipelines using GitHub Actions, and deploy both applications to Vercel.

## 1. Repository setup

- Use the React frontend and Spring Boot backend applications provided during the Docker training session. Everyone already has access to these applications.
- Create your own GitHub repository named `actions-yourname`.
  - Example: `actions-muzammil`
- Keep your repository **public**.
- Maintain the frontend and backend in separate directories within the same repository.

## 2. Containerization

- Create separate Dockerfiles for the frontend and backend.
- Follow Docker best practices.
- Create a `compose.yaml` file at the repository root.
- Include PostgreSQL in the Docker Compose configuration.
- Configure application connectivity using environment variables.
- Persist database data using Docker volumes.
- Ensure the complete application runs successfully using:

```bash
docker compose up --build
```

## 3. Vercel configuration

- Create two separate Vercel projects, one for the frontend and another for the backend.
- Configure the respective root directories for both projects.
- Add a `vercel.json` file inside both the frontend and backend directories with the following configuration:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "git": {
    "deploymentEnabled": false
  }
}
```

- Disable Vercel's automatic Git-based deployments.
- Configure the backend to use Vercel's Container runtime.
- All subsequent deployments must be performed through your custom GitHub Actions workflows using the Vercel CLI.
- Do not rely on Vercel's default automatic deployment mechanism.

## 4. GitHub Actions CI/CD pipelines

Create two independent workflow files:

- `.github/workflows/frontend-cicd.yaml`
- `.github/workflows/backend-cicd.yaml`

### Frontend pipeline

- Set up Node.js.
- Install frontend dependencies.
- Run available tests.
- Build the React application.
- Build and validate the frontend Docker image.
- Deploy the frontend to Vercel.

### Backend pipeline

- Set up Java.
- Resolve Maven dependencies.
- Run backend tests.
- Build the Spring Boot application.
- Build and validate the backend Docker image.
- Deploy the backend to Vercel.

## 5. Pipeline requirements

- Automatically trigger workflows based on code changes.
- Implement path-based filtering so that frontend changes trigger the frontend pipeline and backend changes trigger the backend pipeline.
- Run build and test validations when a pull request is raised.
- Automatically deploy the respective application when changes are merged into the `main` branch.
- Support manual workflow execution using `workflow_dispatch`.
- Ensure deployment happens only after successful builds and tests.
- Configure dependency caching wherever applicable.
- Use GitHub Actions Secrets to securely manage deployment credentials.
- Do not hardcode or expose tokens, passwords, or other sensitive information.

## 6. Application deployment

- Deploy both applications to Vercel using their respective GitHub Actions pipelines.
- Configure an external PostgreSQL database for the deployed backend.
- Configure the required environment variables.
- Ensure the deployed frontend communicates with the deployed backend.
- Configure CORS (Cross-Origin Resource Sharing) where required.
- Ensure the deployed application is publicly accessible.
- Verify all application functionalities.
- Ensure database data persists after application redeployment.

## 7. Documentation

Update the README with the following information:

- Application overview.
- Repository structure.
- Docker setup and execution commands.
- CI/CD pipeline architecture.
- Workflow triggers and deployment process.
- Required environment variables.
- Deployed frontend and backend URLs.

## Acceptance criteria

- The repository is public and follows the naming convention `actions-yourname`.
- Both applications are successfully containerized.
- The complete application runs locally using Docker Compose.
- Frontend and backend have separate CI/CD workflow files.
- Both applications contain the required `vercel.json` configuration.
- Vercel's automatic Git-based deployments are disabled.
- Both applications are successfully deployed through GitHub Actions.
- Frontend changes trigger only the frontend pipeline, and backend changes trigger only the backend pipeline.
- Failed builds or tests prevent deployment.
- The deployed frontend successfully communicates with the backend.
- All application functionalities work as expected.
- No sensitive credentials are exposed in the public repository.

## Final submission

Once the task is complete, submit:

1. Public GitHub repository URL.
2. Deployed frontend URL.
3. Deployed backend URL.

Be prepared to demonstrate the complete application and CI/CD process by making changes to the frontend and backend independently and verifying that the respective pipelines automatically build and deploy the changes.
