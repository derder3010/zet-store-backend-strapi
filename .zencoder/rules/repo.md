---
description: Repository Information Overview
alwaysApply: true
---

# Strapi Backend Information

## Summary

A Strapi-based backend application for a content management system, providing API endpoints for various content types including articles, products, categories, and more. The application is built with TypeScript and uses Strapi v5.23.0.

## Structure

- **config/**: Configuration files for Strapi (admin, API, database, middlewares, plugins, server)
- **src/**: Source code containing API definitions, components, and admin customization
  - **api/**: API endpoints for content types (article, product, category, etc.)
  - **components/**: Reusable components for content types
  - **admin/**: Admin panel customization
- **public/**: Public assets and uploaded files
- **scripts/**: Utility scripts including data seeding
- **types/**: TypeScript type definitions

## Language & Runtime

**Language**: TypeScript
**Version**: TypeScript 5.x
**Runtime**: Node.js (>=18.0.0 <=22.x.x)
**Build System**: Strapi build system
**Package Manager**: npm/yarn/bun (bun.lock present)

## Dependencies

**Main Dependencies**:

- @strapi/strapi: 5.23.0
- @strapi/plugin-users-permissions: 5.23.0
- @strapi/plugin-cloud: 5.23.0
- better-sqlite3: 11.3.0
- react: ^18.0.0
- react-dom: ^18.0.0
- react-router-dom: ^6.0.0
- styled-components: ^6.0.0

**Development Dependencies**:

- @types/node: ^20
- @types/react: ^18
- @types/react-dom: ^18
- typescript: ^5

## Build & Installation

```bash
# Install dependencies
npm install
# or
yarn install
# or
bun install

# Development mode
npm run develop
# or
yarn develop

# Build for production
npm run build
# or
yarn build

# Start production server
npm run start
# or
yarn start
```

## Docker

**Configuration**: Docker Compose setup with two services:

- **strapi**: Main application container
- **strapiDB**: PostgreSQL 16.0 database container

**Docker Compose Command**:

```bash
docker-compose up -d
```

**Environment Variables**: Configured via .env file (see .env.example for required variables)

## Database

**Default**: SQLite (better-sqlite3)
**Supported**: PostgreSQL, MySQL, SQLite
**Configuration**: Defined in config/database.ts
**Docker Setup**: PostgreSQL 16.0 Alpine

## Content Types

The application includes several content types:

- Article
- Category
- Product
- Product Feature
- FAQ
- Testimonial
- About
- Global settings

## Seeding

**Seed Script**: scripts/seed.js
**Command**:

```bash
npm run seed:example
```

The script imports initial data including categories, authors, articles, and global settings.
