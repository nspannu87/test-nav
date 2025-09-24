# Quick Start Guide

Get up and running with the project in just a few minutes.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Git**

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/example/project.git
cd project
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Environment Setup
```bash
# Copy environment template
cp .env.example .env

# Edit environment variables
nano .env
```

Required environment variables:
```env
# API Configuration
API_BASE_URL=https://api.example.com/v1
API_KEY=your_api_key_here

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Authentication
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRES_IN=1h

# Third-party Services
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
```

### 4. Database Setup
```bash
# Run database migrations
npm run db:migrate

# Seed initial data
npm run db:seed
```

### 5. Start Development Server
```bash
npm run dev
```

The application will be available at `http://localhost:3000`.

## First Steps

### 1. Create Your First User

```javascript
// Register a new user
const response = await fetch('/api/v1/auth/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'SecurePass123!',
    firstName: 'John',
    lastName: 'Doe'
  })
});

const data = await response.json();
console.log('User created:', data);
```

### 2. Login and Get Token

```javascript
// Login user
const loginResponse = await fetch('/api/v1/auth/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'SecurePass123!'
  })
});

const loginData = await loginResponse.json();
const token = loginData.data.token;

// Store token for future requests
localStorage.setItem('authToken', token);
```

### 3. Make Your First API Call

```javascript
// Get user profile
const profileResponse = await fetch('/api/v1/auth/me', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});

const profile = await profileResponse.json();
console.log('User profile:', profile);
```

## Basic Component Usage

### 1. Import Components
```javascript
import { Button, Input, Card } from '@/components';
```

### 2. Create a Simple Form
```jsx
import React, { useState } from 'react';
import { Button, Input, Card } from '@/components';

function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    try {
      const response = await fetch('/api/v1/contact', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${localStorage.getItem('authToken')}`
        },
        body: JSON.stringify(formData)
      });

      if (response.ok) {
        alert('Message sent successfully!');
        setFormData({ name: '', email: '', message: '' });
      }
    } catch (error) {
      console.error('Error sending message:', error);
    }
  };

  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };

  return (
    <Card>
      <Card.Header>
        <h2>Contact Us</h2>
      </Card.Header>
      <Card.Body>
        <form onSubmit={handleSubmit}>
          <Input
            label="Name"
            name="name"
            value={formData.name}
            onChange={handleChange}
            required
          />
          
          <Input
            label="Email"
            name="email"
            type="email"
            value={formData.email}
            onChange={handleChange}
            required
          />
          
          <Input
            label="Message"
            name="message"
            type="textarea"
            value={formData.message}
            onChange={handleChange}
            required
          />
          
          <Button type="submit" variant="primary">
            Send Message
          </Button>
        </form>
      </Card.Body>
    </Card>
  );
}

export default ContactForm;
```

## Project Structure

```
project/
├── src/
│   ├── components/        # Reusable UI components
│   ├── pages/            # Page components
│   ├── hooks/            # Custom React hooks
│   ├── services/         # API services
│   ├── utils/            # Utility functions
│   └── styles/           # Global styles
├── public/               # Static assets
├── docs/                 # Documentation
├── tests/                # Test files
└── package.json          # Dependencies and scripts
```

## Available Scripts

```bash
# Development
npm run dev              # Start development server
npm run build            # Build for production
npm run start            # Start production server

# Testing
npm run test             # Run unit tests
npm run test:watch       # Run tests in watch mode
npm run test:coverage    # Run tests with coverage

# Database
npm run db:migrate       # Run database migrations
npm run db:seed          # Seed database with sample data
npm run db:reset         # Reset database

# Linting
npm run lint             # Run ESLint
npm run lint:fix         # Fix ESLint errors
npm run format           # Format code with Prettier
```

## Next Steps

Now that you have the basics set up, explore these areas:

1. **API Documentation** - Learn about all available endpoints
2. **Component Library** - Discover UI components
3. **Examples** - See practical implementations
4. **Guides** - Follow step-by-step tutorials

## Common Issues

### Port Already in Use
```bash
# Kill process using port 3000
npx kill-port 3000

# Or use a different port
PORT=3001 npm run dev
```

### Database Connection Issues
```bash
# Check if PostgreSQL is running
sudo service postgresql status

# Start PostgreSQL
sudo service postgresql start
```

### Environment Variables Not Loading
```bash
# Ensure .env file is in project root
ls -la .env

# Check environment variables are loaded
node -e "console.log(process.env.API_BASE_URL)"
```

## Getting Help

- **Documentation**: Check the [API docs](../api/) and [Component docs](../components/)
- **Examples**: Browse [Usage Examples](../examples/)
- **Issues**: Report bugs on [GitHub Issues](https://github.com/example/project/issues)
- **Community**: Join our [Discord server](https://discord.gg/example)

## What's Next?

Ready to dive deeper? Check out these guides:

- [Authentication Guide](./authentication.md) - User management
- [API Integration](./first-api-call.md) - Working with APIs
- [Component Usage](./basic-components.md) - UI components
- [Deployment Guide](../guides/deployment.md) - Deploy to production