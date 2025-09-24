# Installation Guide

Complete guide to installing and setting up the project from scratch.

## Overview

This guide will walk you through installing the project, configuring the environment, and getting it running on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software
- **Node.js** (v16.0.0 or higher)
- **npm** (v7.0.0 or higher) or **yarn** (v1.22.0 or higher)
- **Git** (v2.20.0 or higher)
- **PostgreSQL** (v12.0 or higher) or **MySQL** (v8.0 or higher)

### Optional Software
- **Docker** (v20.0 or higher) - For containerized deployment
- **Redis** (v6.0 or higher) - For caching and sessions
- **MongoDB** (v4.4 or higher) - For document storage

## Installation Methods

### Method 1: Direct Installation (Recommended)

#### Step 1: Clone the Repository
```bash
# Clone the repository
git clone https://github.com/example/project.git

# Navigate to project directory
cd project
```

#### Step 2: Install Dependencies
```bash
# Using npm
npm install

# Or using yarn
yarn install
```

#### Step 3: Environment Configuration
```bash
# Copy environment template
cp .env.example .env

# Edit environment variables
nano .env
# or
code .env
```

#### Step 4: Database Setup
```bash
# Create database
createdb project_db

# Run migrations
npm run db:migrate

# Seed initial data
npm run db:seed
```

#### Step 5: Start Development Server
```bash
npm run dev
```

### Method 2: Docker Installation

#### Step 1: Clone Repository
```bash
git clone https://github.com/example/project.git
cd project
```

#### Step 2: Docker Setup
```bash
# Build and start containers
docker-compose up -d

# Run database migrations
docker-compose exec app npm run db:migrate

# Seed initial data
docker-compose exec app npm run db:seed
```

#### Step 3: Access Application
The application will be available at `http://localhost:3000`.

### Method 3: Cloud Installation

#### Using Heroku
```bash
# Install Heroku CLI
npm install -g heroku

# Login to Heroku
heroku login

# Create Heroku app
heroku create your-app-name

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set DATABASE_URL=your_database_url

# Deploy
git push heroku main
```

#### Using Vercel
```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy
vercel
```

## Environment Configuration

### Required Environment Variables

Create a `.env` file in the project root with the following variables:

```env
# Application
NODE_ENV=development
PORT=3000
APP_NAME=My Project
APP_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/project_db
DB_HOST=localhost
DB_PORT=5432
DB_NAME=project_db
DB_USER=user
DB_PASSWORD=password

# Authentication
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRES_IN=1h
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRES_IN=7d

# API Configuration
API_BASE_URL=https://api.example.com/v1
API_KEY=your_api_key_here
API_TIMEOUT=30000

# Email Service
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
FROM_EMAIL=noreply@example.com

# File Storage
STORAGE_TYPE=local
STORAGE_PATH=./uploads
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=us-east-1
AWS_S3_BUCKET=your-bucket-name

# Redis (Optional)
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=your_redis_password

# Third-party Services
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Monitoring
SENTRY_DSN=your_sentry_dsn
LOG_LEVEL=info
```

### Optional Environment Variables

```env
# Development
DEBUG=true
VERBOSE_LOGGING=true
HOT_RELOAD=true

# Testing
TEST_DATABASE_URL=postgresql://user:password@localhost:5432/project_test_db
TEST_REDIS_URL=redis://localhost:6379/1

# Security
CORS_ORIGIN=http://localhost:3000
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Performance
CACHE_TTL=3600
MAX_FILE_SIZE=10485760
UPLOAD_LIMIT=10
```

## Database Setup

### PostgreSQL Setup

#### Install PostgreSQL
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib

# macOS
brew install postgresql

# Windows
# Download from https://www.postgresql.org/download/windows/
```

#### Create Database
```bash
# Connect to PostgreSQL
sudo -u postgres psql

# Create database
CREATE DATABASE project_db;

# Create user
CREATE USER project_user WITH PASSWORD 'secure_password';

# Grant privileges
GRANT ALL PRIVILEGES ON DATABASE project_db TO project_user;

# Exit
\q
```

#### Run Migrations
```bash
# Run database migrations
npm run db:migrate

# Check migration status
npm run db:migrate:status

# Rollback if needed
npm run db:migrate:rollback
```

### MySQL Setup

#### Install MySQL
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install mysql-server

# macOS
brew install mysql

# Windows
# Download from https://dev.mysql.com/downloads/mysql/
```

#### Create Database
```bash
# Connect to MySQL
mysql -u root -p

# Create database
CREATE DATABASE project_db;

# Create user
CREATE USER 'project_user'@'localhost' IDENTIFIED BY 'secure_password';

# Grant privileges
GRANT ALL PRIVILEGES ON project_db.* TO 'project_user'@'localhost';
FLUSH PRIVILEGES;

# Exit
EXIT;
```

## Verification

### Check Installation
```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check project dependencies
npm list

# Check database connection
npm run db:test
```

### Test Application
```bash
# Start development server
npm run dev

# In another terminal, test API
curl http://localhost:3000/api/health

# Expected response
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00Z",
  "version": "1.0.0"
}
```

### Run Tests
```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test -- --testNamePattern="User API"
```

## Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Find process using port 3000
lsof -i :3000

# Kill process
kill -9 <PID>

# Or use different port
PORT=3001 npm run dev
```

#### Database Connection Issues
```bash
# Check if PostgreSQL is running
sudo service postgresql status

# Start PostgreSQL
sudo service postgresql start

# Check connection
psql -h localhost -U project_user -d project_db
```

#### Permission Issues
```bash
# Fix npm permissions
sudo chown -R $(whoami) ~/.npm

# Fix project permissions
sudo chown -R $(whoami) /path/to/project
```

#### Memory Issues
```bash
# Increase Node.js memory limit
export NODE_OPTIONS="--max-old-space-size=4096"

# Or add to package.json scripts
"dev": "NODE_OPTIONS='--max-old-space-size=4096' node server.js"
```

### Environment Issues

#### Missing Environment Variables
```bash
# Check if .env file exists
ls -la .env

# Check environment variables
node -e "console.log(process.env.NODE_ENV)"

# Load environment variables
source .env
```

#### Database Migration Issues
```bash
# Reset database
npm run db:reset

# Run migrations from scratch
npm run db:migrate:reset
npm run db:migrate
npm run db:seed
```

## Next Steps

After successful installation:

1. **Read the Documentation** - Check [API docs](../api/) and [Component docs](../components/)
2. **Explore Examples** - See [Usage Examples](../examples/)
3. **Follow Tutorials** - Complete [Getting Started Guide](../examples/getting-started/quick-start.md)
4. **Set up Development** - Configure your [Development Environment](./development-setup.md)
5. **Deploy to Production** - Follow the [Deployment Guide](./deployment.md)

## Support

If you encounter issues:

- **Check Troubleshooting** - Look for solutions above
- **Search Documentation** - Use the search function
- **Community Forum** - Ask questions in the community
- **GitHub Issues** - Report bugs and request features
- **Email Support** - Contact support@example.com

## Additional Resources

- **Video Tutorials** - [YouTube Channel](https://youtube.com/example)
- **Community Discord** - [Discord Server](https://discord.gg/example)
- **Blog Posts** - [Technical Blog](https://blog.example.com)
- **Newsletter** - [Subscribe for Updates](https://example.com/newsletter)