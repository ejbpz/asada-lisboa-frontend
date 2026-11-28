
# ASADA de Urbanización Lisboa - Frontend

Frontend application for the ASADA de Urbanización Lisboa institutional website and administrative platform.

Built with Angular 20 and TypeScript, the application provides a public-facing website and an administrative panel for managing institutional content. It uses Angular Server-Side Rendering (SSR) for public pages and communicates with a dedicated ASP.NET Core REST API.

## Features

### Public Website

- **Home Page:** Institutional landing page.
- **News:** Publication and visualization of institutional news.
- **Documents:** Access to institutional documents.
- **Images:** Institutional image gallery.
- **Board of Directors:** Information about the organization's board members.
- **About Us:** Institutional information and general details.
- **Contact:** Contact information and communication form.

### Administrative Panel

The administrative panel provides content management functionality, including:

- Contact information management.
- Institutional information management.
- User management.
- Board of directors management.
- News management.
- Image management.
- Document management.

Access to administrative functionality is controlled through role-based authorization. Depending on the assigned role, users can have read-only permissions, create and update permissions, or full access including deletion.

### Additional Features

- JWT-based authentication.
- Access token and refresh token management.
- HTTP interceptors for authentication and API request handling.
- Automatic token refresh when an authenticated request returns an unauthorized response.
- Route guards for protected sections.
- Global error handling.
- Toast notifications for application feedback.
- Rich text editing for news content, including image uploads.
- CAPTCHA integration.

## Technologies

| Technology | Purpose |
|---|---|
| Angular 20 | Frontend framework |
| TypeScript | Application development |
| Angular SSR | Server-Side Rendering |
| RxJS | Reactive programming |
| Angular Signals | Reactive state management |
| Angular Reactive Forms | Form handling and validation |
| Tailwind CSS 4 | Utility-first styling |
| DaisyUI 5 | UI components |
| Angular Editor | Rich text editing |
| Jasmine | Unit testing framework |
| Karma | Test runner |
| Node.js 22.21 | Build and SSR runtime |
| Docker | Containerization |

## Architecture

### Server-Side Rendering

The application uses Angular SSR to render public-facing pages on the server before delivering them to the browser.

This approach improves the initial rendering experience and supports search engine crawlability and indexing.

The administrative panel is intended for client-side interaction, while SSR is primarily used for the public website.

### Backend Integration

The frontend exclusively consumes the ASADA de Urbanización Lisboa backend API.

**Backend repository:**  
[asada-lisboa-backend](https://github.com/ejbpz/asada-lisboa-backend)

The API provides authentication, authorization, institutional content management, and the data required by the public website.

The frontend centralizes API communication through its services and uses HTTP interceptors to handle common request operations, including:

- API version headers.
- JWT authorization headers.
- Access token refresh.
- Authentication failure handling.

### Authentication and Authorization

Authentication is based on JSON Web Tokens (JWT).

The authentication service manages access and refresh tokens, expiration information, and the application's authentication state.

HTTP interceptors attach authorization headers to applicable requests. When an authenticated request receives an HTTP 401 response, the interceptor attempts to refresh the access token and retry the original request.

If token renewal fails, the authentication session is cleared.

Route guards protect administrative routes, while the backend remains responsible for enforcing API authorization.

## Getting Started

### Prerequisites

- Node.js 22.21 or compatible version.
- npm.
- Access to the ASADA backend API.

### Configuration

The application uses Angular environment files located in `src/environments/`.

These files are excluded from version control. A configuration template is provided as a reference.

The environment configuration includes:

| Property | Description |
|---|---|
| `production` | Indicates whether the application uses production configuration. |
| `RECAPTCHA_REQUEST` | Public CAPTCHA site key. |
| `API_URL_BASE` | Base URL of the backend API. |
| `APP_DOMAIN` | Application domain. |
| `API_URL_CONTENT` | Base URL used to access backend content and resources. |
| `API_URL_ADMIN` | Administrative API endpoint. |
| `API_URL_ACCOUNT` | Authentication API endpoint. |
| `API_URL_CLIENT` | Client-related API endpoint. |
| `APP_URL` | Frontend application URL. |

Configure the environment files with the appropriate URLs for your environment.

The Angular build configuration uses:

- `environment.development.ts` for development builds.
- `environment.ts` for production builds.

**Important:** These values are incorporated into the application during the Angular build process. They are not Docker runtime environment variables. Changing an API URL or other environment value requires rebuilding the application image.

Do not commit actual environment configuration files or sensitive credentials to the repository.

### Installation

Clone the repository:

```bash
git clone https://github.com/ejbpz/asada-lisboa-frontend.git
cd asada-lisboa-frontend
```

Install dependencies:

```bash
npm ci
```

### Development Server

Start the development server:

```bash
npm start
```

The application is available at:

```text
http://localhost:4200
```

The development server is configured to listen on all network interfaces.

### Production Build

Build the application using the production configuration:

```bash
npm run build
```

The application is built with Angular's production configuration and generates the browser and server bundles required for SSR.

## Testing

The project uses Jasmine and Karma for unit testing.

Tests are implemented across the application's Core, Shared, and Features areas.

Available commands:

| Command | Description |
|---|---|
| `npm test` | Runs unit tests. |
| `npm run test:coverage` | Runs unit tests and generates a coverage report. |
| `npm run test:headless` | Runs tests using Chrome Headless. |
| `npm run test:ci` | Runs tests in headless mode and generates a coverage report. |

## Docker

The application includes a multi-stage Dockerfile that builds and runs the Angular SSR application.

### Docker Image

The published image is available on Docker Hub:

[ejbpz/asada-lisboa-frontend](https://hub.docker.com/r/ejbpz/asada-lisboa-frontend)

Pull the image:

```bash
docker pull ejbpz/asada-lisboa-frontend:catalina
```

### Run the Container

```bash
docker run -d \
  --name asada-lisboa-frontend \
  --restart always \
  -p 4000:4000 \
  ejbpz/asada-lisboa-frontend:catalina
```

The application is exposed on port `4000`.

Once running, it can be accessed at:

```text
http://localhost:4000
```

### Docker Build

To build the image locally:

```bash
docker build -t asada-lisboa-frontend .
```

The Dockerfile uses two stages:

1. **Build:** Installs dependencies and compiles the Angular application using Node.js 22.21 Alpine.
2. **Production:** Installs production dependencies, copies the generated application bundles, and runs the SSR server using Node.js.

The production container executes the generated SSR entry point:

```bash
node dist/asada-lisboa-frontend/server/server.mjs
```

No Docker runtime environment variables or persistent volumes are required by the frontend.

**Backend dependency:** The frontend requires the backend API to be available for data retrieval and administrative operations. The frontend container can start independently, but requests that depend on an unavailable backend will fail until the API becomes accessible.

**Configuration note:** The API URLs are defined in Angular environment files and incorporated during the build. To deploy the frontend against a different backend address, update the appropriate environment configuration and rebuild the Docker image.

## Related Projects

- **Frontend:** [asada-lisboa-frontend](https://github.com/ejbpz/asada-lisboa-frontend)
- **Backend:** [asada-lisboa-backend](https://github.com/ejbpz/asada-lisboa-backend)
- **Docker Hub:** [ejbpz/asada-lisboa-frontend](https://hub.docker.com/r/ejbpz/asada-lisboa-frontend)

## Author

Developed and maintained by **ejbpz**.

## License

Copyright (C) 2026 ejbpz.

This project is licensed under the **GNU General Public License v3.0 only**.

You are free to use, study, modify, and distribute this software under the terms and conditions of the license.

See the [LICENSE](LICENSE) file for the complete license text.
