# Data Profiler Application

## Overview

This is a Flask-based web application that enables users to upload datasets (CSV and Excel files) and generate comprehensive data profiling reports. The application uses Replit Authentication for user management and ydata-profiling (formerly pandas-profiling) to create interactive data analysis reports. Users can manage multiple datasets through a dashboard interface and view detailed statistical analyses and visualizations of their data.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: The frontend uses Bootstrap 5 for responsive UI components with Bootstrap Icons for visual elements. Server-side rendering is implemented through Jinja2 templates.

**Template Structure**: The application follows a base template pattern with `base.html` providing the common layout (navigation, flash messages, footer) that is extended by page-specific templates (landing, dashboard, upload, profile). This promotes consistency and reduces code duplication.

**Authentication UI**: The landing page serves as the entry point for unauthenticated users, while authenticated users are redirected to a dashboard showing their uploaded datasets. A dropdown navigation menu provides access to key features (dashboard, upload, logout).

### Backend Architecture

**Framework**: Flask is used as the lightweight web framework with a modular structure separating concerns across files:
- `app.py`: Application initialization and configuration
- `routes.py`: HTTP endpoint handlers
- `models.py`: Database schema definitions
- `replit_auth.py`: Authentication logic
- `main.py`: Application entry point

**Request Flow**: The application uses Flask's `@before_request` decorator to ensure sessions are permanent. Routes are protected with a `@require_login` decorator that enforces authentication before accessing protected resources.

**File Upload Strategy**: Files are stored in an `uploads` folder with size limits enforced (50MB max). Filenames are sanitized using `secure_filename()` and timestamped to prevent collisions. Only CSV and Excel formats are permitted.

**Data Processing Pipeline**: When datasets are uploaded, they are saved to disk and tracked in the database. Profile generation is triggered separately (not automatic on upload), using ydata-profiling to analyze the dataset and generate an HTML report. The report path is stored in the database for later retrieval.

### Data Storage Solutions

**Database**: PostgreSQL is used via SQLAlchemy ORM with Flask-SQLAlchemy integration. The connection uses environment variables for configuration and includes connection pooling with pre-ping health checks and 300-second pool recycling.

**Schema Design**:
- `users` table: Stores user identity information from Replit Auth (id, email, name, profile image)
- `oauth` table: Manages OAuth tokens with browser session keys to support multiple sessions per user
- `datasets` table: Tracks uploaded files with metadata (filename, size, upload timestamp, profile generation status)

**Relationships**: The schema implements one-to-many relationships between users and datasets, with cascade delete ensuring that when a user is deleted, their datasets are also removed.

**File Storage**: Uploaded datasets and generated profile reports are stored on the filesystem in the `uploads` folder, with database records storing file paths rather than binary data. This hybrid approach balances database performance with data persistence needs.

### Authentication and Authorization

**Replit OAuth Integration**: The application uses Flask-Dance to implement OAuth2 authentication with Replit as the identity provider. This handles the OAuth flow, token storage, and session management.

**Custom Storage Backend**: A `UserSessionStorage` class extends Flask-Dance's storage to associate OAuth tokens with specific browser sessions, allowing users to authenticate from multiple devices simultaneously.

**Session Management**: Flask-Login manages user sessions, with the `load_user` function retrieving user records by ID. Sessions are made permanent to persist across browser restarts.

**Access Control**: The `@require_login` decorator (defined in replit_auth.py but not shown in full) protects routes requiring authentication. The User model implements Flask-Login's `UserMixin` to provide required authentication properties.

**User Model Requirements**: The User and OAuth tables are marked as mandatory for Replit Auth functionality and should not be dropped during schema migrations.

### External Dependencies

**Authentication Service**: Replit OAuth2 provider handles user authentication and identity management. The application relies on Replit's authorization server for login flows.

**Data Profiling Library**: ydata-profiling (formerly pandas-profiling) generates comprehensive statistical reports including distributions, correlations, missing values analysis, and interactive visualizations. This runs server-side and produces HTML reports.

**Data Processing**: pandas library reads CSV and Excel files for data manipulation before profiling.

**Database**: PostgreSQL database is required, with connection details provided via the `DATABASE_URL` environment variable.

**Environment Variables**:
- `SESSION_SECRET`: Flask session encryption key
- `DATABASE_URL`: PostgreSQL connection string
- OAuth credentials for Replit (configured in replit_auth.py)

**Frontend CDN Resources**: Bootstrap 5 CSS/JS and Bootstrap Icons are loaded from CDN (jsDelivr) rather than bundled locally.

**Proxy Configuration**: The application uses Werkzeug's ProxyFix middleware to handle proxy headers correctly when deployed behind a reverse proxy (common in Replit deployments).