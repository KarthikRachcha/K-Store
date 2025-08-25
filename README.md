# K-Store Ecommerce Platform

A modern, microservices-based ecommerce platform built with Node.js.

## 🏗️ Architecture

```
ecommerce-platform/
│── services/              # All microservices
│   ├── user-service/     # User management & auth
│   ├── product-service/  # Product catalog
│   ├── cart-service/     # Shopping cart
│   ├── order-service/    # Order management
│   ├── payment-service/  # Payment processing
│── infra/                # Infrastructure configs
│   ├── docker-compose.yml
│   ├── nginx.conf
│── frontend/             # React/Next.js app
│── docs/                 # Documentation
│── .github/workflows/    # CI/CD pipelines
```

## 🚀 Getting Started

1. Clone the repository
2. Navigate to any service directory
3. Run `npm install`
4. Run `npm run dev` for development

## 📚 Services

- **User Service**: Authentication, user profiles, permissions
- **Product Service**: Product catalog, inventory, categories
- **Cart Service**: Shopping cart, wishlist management
- **Order Service**: Order processing, fulfillment
- **Payment Service**: Payment gateways, transactions

## 🛠️ Tech Stack

- **Backend**: Node.js, Express
- **Database**: MongoDB, Redis
- **Frontend**: React, Next.js
- **Infrastructure**: Docker, Docker Compose
- **CI/CD**: GitHub Actions

## 📖 Documentation

See the [docs/](docs/) directory for detailed documentation.

## 🤝 Contributing

This is a learning project for microservices architecture.
