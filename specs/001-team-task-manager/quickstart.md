# Quick Start: Team Task Manager

## Prerequisites
- Docker and Docker Compose
- PHP 8.3+
- Composer
- Node.js 18+ and npm/yarn

## Local Setup

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd team-task-manager
   ```

2. Install PHP dependencies:
   ```bash
   composer install
   ```

3. Install frontend dependencies:
   ```bash
   npm install
   ```

4. Copy environment configuration:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. Configure database connection in `.env`.

6. Start containers:
   ```bash
   docker compose up -d
   ```

7. Run database migrations:
   ```bash
   php artisan migrate
   ```

8. Build frontend assets:
   ```bash
   npm run build
   ```

9. Start the application:
   ```bash
   php artisan serve
   ```

## Recommended Local URLs
- App: `http://127.0.0.1:8000`
- Database: `localhost` on the configured container port

## Notes
- If Laravel Sail is used, replace Docker Compose commands with `./vendor/bin/sail up -d`.
- If the repository later includes a Docker setup under `docker/`, use `docker compose -f docker/docker-compose.yml up -d`.
