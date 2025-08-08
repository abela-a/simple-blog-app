# 📝 Simple Blog App

A modern full-stack blog application built with Laravel backend and Nuxt.js frontend. This repository contains a complete blogging platform with user authentication, post management, content publishing workflows, and image handling capabilities. The project demonstrates clean architecture, RESTful API design, modern frontend development, and containerized deployment strategies.

---

## 📑 About this Project

This project showcases full-stack development expertise, combining the power of Laravel's robust backend framework with Nuxt.js's modern frontend capabilities. The application implements advanced features like SEO optimization, content publishing workflows, user authentication, and responsive design. It's designed to be scalable, maintainable, and production-ready with Docker support for consistent deployment across different environments.

### Tech Stack

#### Backend

-   Language: PHP `8.2`
-   Framework: Laravel `12.x`
-   Database: PostgreSQL / MySQL / SQLite
-   Authentication: Laravel Sanctum
-   Documentation: L5-Swagger (OpenAPI)
-   Testing: PHPUnit
-   Cache: Redis

#### Frontend

-   Framework: Nuxt.js `4.x`
-   Language: TypeScript
-   UI Library: Nuxt UI
-   Authentication: nuxt-auth-sanctum
-   Styling: Tailwind CSS (via Nuxt UI)

#### Infrastructure

-   Containerization: Docker & Docker Compose
-   Web Server: Nginx
-   Database: PostgreSQL
-   Cache: Redis

### Architecture

The project follows a clean architecture approach with:

-   **Repository Pattern**: Separating data access logic from business logic
-   **API-First Design**: RESTful API that can serve multiple frontends
-   **Microservices Ready**: Containerized services for scalability
-   **SOLID Principles**: Maintainable and testable code structure

### Git Submodules Structure

This project uses Git submodules to manage the backend and frontend as separate repositories:

```
simple-blog-app/                    # Main repository
├── backend/                        # Git submodule
│   └── (Laravel application)       # https://github.com/abela-a/simple-blog-backend.git
├── frontend/                       # Git submodule
│   └── (Nuxt.js application)       # https://github.com/abela-a/simple-blog-frontend.git
├── docker/                         # Docker configuration
├── nginx/                          # Nginx configuration
└── .gitmodules                     # Submodule configuration
```

**Benefits of this structure:**

-   **Independent Development**: Backend and frontend can be developed, versioned, and deployed independently
-   **Reusable Components**: Backend API can serve multiple frontends (web, mobile, etc.)
-   **Team Collaboration**: Different teams can work on backend and frontend with separate repositories
-   **CI/CD Flexibility**: Each component can have its own build and deployment pipeline

---

## ⚡ Getting Started

### Prerequisites

-   Docker & Docker Compose
-   Git

### Quick Start with Docker

1. Clone the repository with submodules:

    ```bash
    git clone --recursive <repository-url> simple-blog-app
    cd simple-blog-app
    ```

    **Important**: This project uses Git submodules for backend and frontend. If you already cloned without `--recursive`, initialize submodules:

    ```bash
    git submodule update --init --recursive
    ```

2. Set up environment files:

    ```bash
    # Backend environment
    cp backend/.env.example backend/.env

    # Frontend environment (if needed)
    cp frontend/.env.example frontend/.env

    # Docker environment
    cp docker/.env.example docker/.env
    ```

3. Configure environment variables in `docker/.env`:

    ```env
    # Database
    DB_NAME=simple_blog
    DB_USER=simple_blog_user
    DB_PASSWORD=simple_blog_password
    DB_PORT=5432

    # Redis
    REDIS_PORT=6379

    # Application ports
    FRONTEND_PORT=3000
    BACKEND_PORT=9000
    APP_PORT=8080
    ```

4. Start the application:

    ```bash
    cd docker
    docker-compose -f compose.local.yml up -d
    ```

5. Set up the database:

    ```bash
    # Run migrations and seeders
    docker-compose -f compose.local.yml exec backend php artisan migrate --seed

    # Generate API documentation
    docker-compose -f compose.local.yml exec backend php artisan l5-swagger:generate
    ```

6. Access the application:
    - **Frontend**: http://localhost:3000
    - **Backend API**: http://localhost:8080/api
    - **API Documentation**: http://localhost:8080/api/documentation

---

## 🏗️ Manual Setup (Development)

### Backend Setup

1. Navigate to backend directory:

    ```bash
    cd backend
    ```

2. Install dependencies:

    ```bash
    composer install
    ```

3. Set up environment:

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

4. Configure database in `.env`:

    ```env
    DB_CONNECTION=sqlite
    DB_DATABASE=/absolute/path/to/database.sqlite
    ```

5. Set up database:

    ```bash
    touch database/database.sqlite
    php artisan migrate --seed
    php artisan storage:link
    ```

6. Start the server:

    ```bash
    php artisan serve
    ```

### Frontend Setup

1. Navigate to frontend directory:

    ```bash
    cd frontend
    ```

2. Install dependencies:

    ```bash
    npm install
    ```

3. Start development server:

    ```bash
    npm run dev
    ```

---

## 🔖 API Documentation

The API documentation is available via Swagger UI:

```
http://localhost:8080/api/documentation
```

### API Endpoints Overview

#### Authentication

-   `POST /api/v1/auth/register` - User registration
-   `POST /api/v1/auth/login` - User login
-   `GET /api/v1/auth/me` - Get current user
-   `DELETE /api/v1/auth/logout` - Logout

#### Posts (Public)

-   `GET /api/v1/posts/published` - Get published posts
-   `GET /api/v1/posts/{slug}/public` - Get single published post

#### Posts (Protected)

-   `GET /api/v1/posts` - List user's posts
-   `POST /api/v1/posts` - Create new post
-   `GET /api/v1/posts/{id}` - Get specific post
-   `PUT /api/v1/posts/{id}` - Update post
-   `DELETE /api/v1/posts/{id}` - Delete post
-   `POST /api/v1/posts/{id}/publish` - Publish post
-   `POST /api/v1/posts/{id}/unpublish` - Unpublish post

#### Users & Images

-   `GET /api/v1/users` - List users
-   `GET /api/v1/users/{userId}/posts` - Get posts by user
-   `POST /api/v1/images/upload` - Upload image
-   `DELETE /api/v1/images/delete` - Delete image

---

## ✨ Features

### Core Features

-   **User Authentication**: Secure registration and login system
-   **Post Management**: Create, edit, delete blog posts with rich content
-   **Content Publishing**: Draft and publish workflow for content control
-   **Image Management**: Upload and manage featured images and content images
-   **SEO Optimization**: Meta titles, descriptions, keywords for better search visibility
-   **Responsive Design**: Mobile-first responsive user interface

### Advanced Features

-   **Search & Filtering**: Find posts by title, content, category, and tags
-   **Reading Time Estimation**: Automatic calculation based on content length
-   **Slug Generation**: SEO-friendly URLs with automatic slug generation
-   **Content Categorization**: Organize posts with categories and tags
-   **User Profiles**: Manage user information and post history

### Technical Features

-   **API Documentation**: Interactive Swagger/OpenAPI documentation
-   **Repository Pattern**: Clean separation of concerns in backend
-   **TypeScript Support**: Type-safe frontend development
-   **Docker Support**: Containerized deployment for all environments
-   **Caching**: Redis integration for improved performance
-   **Testing**: Comprehensive test suites for both frontend and backend

---

## 🗄️ Database Schema

### Users Table

-   Standard Laravel user fields (name, email, password)
-   Email verification timestamps
-   Account creation and update tracking

### Posts Table

-   Content fields: title, content, excerpt
-   SEO fields: meta_title, meta_description, meta_keywords
-   Publishing: status, is_published, published_at
-   Organization: category_code, tags (JSON)
-   Media: featured_image
-   Metrics: reading_time, view_count
-   Relations: user_id (author)

---

## 🐳 Docker Architecture

The application uses a multi-container Docker setup:

### Services

-   **nginx**: Web server and reverse proxy
-   **frontend**: Nuxt.js application server
-   **backend**: Laravel PHP-FPM application
-   **db**: PostgreSQL database
-   **redis**: Cache and session store

### Container Communication

```
Internet → Nginx → Frontend (Nuxt.js)
              ↓
           Backend (Laravel) → Database (PostgreSQL)
              ↓                      ↓
           Redis (Cache)         Redis (Sessions)
```

### Environment Configurations

-   **Local Development**: `compose.local.yml`
-   **Production**: `compose.prod.yml`

---

## 📝 Testing

### Backend Testing

```bash
# Run all tests
cd backend
composer test

# Run with coverage
php artisan test --coverage

# Run specific test suite
php artisan test --testsuite=Feature
```

### Frontend Testing

```bash
# Run frontend tests (when implemented)
cd frontend
npm run test
```

---

## 🚀 Deployment

### Production Deployment

1. Set up production environment:

    ```bash
    cp docker/.env.example docker/.env.prod
    # Configure production settings
    ```

2. Deploy with production compose:

    ```bash
    docker-compose -f compose.prod.yml up -d
    ```

3. Run production setup:

    ```bash
    docker-compose -f compose.prod.yml exec backend php artisan migrate --force
    docker-compose -f compose.prod.yml exec backend php artisan config:cache
    docker-compose -f compose.prod.yml exec backend php artisan route:cache
    ```

### Environment Variables

Key production environment variables:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=pgsql
DB_HOST=db
DB_DATABASE=simple_blog_production

REDIS_HOST=redis

SANCTUM_STATEFUL_DOMAINS=yourdomain.com
```

---

## 📦 Project Structure

```
simple-blog-app/                    # Main repository
├── backend/                        # Git submodule (Laravel API)
│   ├── app/                        # https://github.com/abela-a/simple-blog-backend.git
│   │   ├── Http/Controllers/       # API Controllers
│   │   ├── Models/                 # Eloquent Models
│   │   ├── Repositories/           # Repository Pattern Implementation
│   │   └── Interfaces/             # Repository Interfaces
│   ├── database/                   # Migrations, Seeders, Factories
│   ├── routes/                     # API Routes
│   └── tests/                      # Backend Tests
├── frontend/                       # Git submodule (Nuxt.js app)
│   ├── pages/                      # https://github.com/abela-a/simple-blog-frontend.git
│   ├── components/                 # Vue Components
│   ├── layouts/                    # Page Layouts
│   ├── composables/                # Vue Composables
│   └── nuxt.config.ts              # Nuxt Configuration
├── docker/                         # Docker configuration
│   ├── compose.local.yml           # Local development
│   ├── compose.prod.yml            # Production deployment
│   └── .env.example                # Environment template
├── nginx/                          # Nginx configuration
│   ├── local.conf                  # Local reverse proxy
│   └── prod.conf                   # Production configuration
├── .gitmodules                     # Git submodules configuration
└── README.md                       # This file
```

---

## 🔧 Development

### Working with Git Submodules

When working with this project, keep in mind the submodule structure:

```bash
# Update all submodules to latest commits
git submodule update --remote

# Update specific submodule
git submodule update --remote backend
git submodule update --remote frontend

# Pull latest changes from main repo and update submodules
git pull && git submodule update --recursive

# Check submodule status
git submodule status

# Make changes in submodules
cd backend
git checkout main
# Make your changes, commit, and push
git add .
git commit -m "Your changes"
git push origin main

# Update main repository to point to new submodule commit
cd ..
git add backend
git commit -m "Update backend submodule"
git push origin main
```

### Adding New Features

1. **Backend**: Create controllers, models, repositories, and tests in the `backend/` submodule
2. **Frontend**: Add pages, components, and composables in the `frontend/` submodule
3. **API**: Update Swagger documentation
4. **Tests**: Write comprehensive test coverage
5. **Integration**: Update Docker compose files if needed

### Code Quality

-   **Backend**: PHPStan for static analysis, Laravel Pint for formatting
-   **Frontend**: ESLint and Prettier for code quality
-   **Git Hooks**: Pre-commit hooks for code quality checks

---

## 📧 Contact

I would greatly appreciate any feedback on my work, as it will help me improve and grow as a developer. If you have any comments, suggestions, or questions regarding this project, please feel free to reach out:

-   **Name**: Abel A Simanungkalit
-   **Email**: [work.abelardhana@gmail.com](mailto:work.abelardhana@gmail.com)
-   **GitHub Profile**: [https://github.com/abela-a](https://github.com/abela-a)

Thank you for taking the time to review this project!
