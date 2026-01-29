# CLAUDE.md - AI Assistant Guidelines for RON Platform

This document provides comprehensive guidance for AI assistants working on the RON (Remote Online Notarization) Platform codebase.

## Project Overview

**RON Platform** is a Remote Online Notarization system designed to facilitate secure, legally compliant notarization sessions conducted remotely via video conferencing.

### Core Capabilities

- **Video Conferencing**: Real-time audio/video sessions between notaries and signers
- **Identity Verification**: Multi-factor identity proofing and credential analysis
- **Document Management**: Upload, annotation, and secure storage of documents
- **Digital Signatures**: Legally binding electronic signature capture
- **Audit Trail**: Comprehensive logging for compliance and legal requirements
- **Notary Credentialing**: Management of notary commissions and certifications

## Repository Structure

```
RON_Platform/
├── CLAUDE.md                 # This file - AI assistant guidelines
├── README.md                 # Project overview and setup instructions
├── docs/                     # Documentation
│   ├── architecture/         # System architecture documents
│   ├── api/                  # API documentation
│   └── guides/               # Developer guides
├── src/                      # Source code
│   ├── api/                  # Backend API services
│   ├── web/                  # Frontend web application
│   ├── shared/               # Shared utilities and types
│   └── services/             # Microservices
├── tests/                    # Test suites
│   ├── unit/                 # Unit tests
│   ├── integration/          # Integration tests
│   └── e2e/                  # End-to-end tests
├── scripts/                  # Build and deployment scripts
├── infra/                    # Infrastructure as code
└── config/                   # Configuration files
```

## Technology Stack

### Backend
- **Language**: TypeScript/Node.js
- **Framework**: Express.js or NestJS
- **Database**: PostgreSQL (primary), Redis (caching/sessions)
- **Authentication**: JWT, OAuth 2.0
- **Video**: WebRTC, third-party video API integrations

### Frontend
- **Framework**: React with TypeScript
- **State Management**: Redux Toolkit or Zustand
- **Styling**: Tailwind CSS or styled-components
- **Testing**: Jest, React Testing Library, Cypress

### Infrastructure
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **CI/CD**: GitHub Actions
- **Cloud**: AWS/GCP/Azure

## Development Conventions

### Code Style

1. **TypeScript Strict Mode**: Always use strict TypeScript configuration
2. **ESLint + Prettier**: Follow configured linting rules
3. **Naming Conventions**:
   - Files: `kebab-case.ts` for utilities, `PascalCase.tsx` for React components
   - Variables/Functions: `camelCase`
   - Constants: `SCREAMING_SNAKE_CASE`
   - Types/Interfaces: `PascalCase` with `I` prefix for interfaces (e.g., `INotarySession`)
   - Enums: `PascalCase` for enum name, `SCREAMING_SNAKE_CASE` for values

4. **File Organization**:
   ```typescript
   // 1. External imports
   import React from 'react';
   import { useQuery } from '@tanstack/react-query';

   // 2. Internal imports (absolute paths)
   import { useAuth } from '@/hooks/useAuth';
   import { Button } from '@/components/ui';

   // 3. Relative imports
   import { formatDate } from './utils';

   // 4. Types
   import type { NotarySession } from '@/types';
   ```

### Git Workflow

1. **Branch Naming**:
   - Features: `feature/description-of-feature`
   - Bug fixes: `fix/description-of-fix`
   - Hotfixes: `hotfix/critical-issue`
   - Claude branches: `claude/task-description-sessionid`

2. **Commit Messages**: Follow Conventional Commits
   ```
   type(scope): description

   [optional body]

   [optional footer]
   ```
   Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

3. **Pull Requests**:
   - Include clear description of changes
   - Reference related issues
   - Ensure all tests pass
   - Request appropriate reviewers

### Testing Requirements

1. **Unit Tests**: Required for all business logic
2. **Integration Tests**: Required for API endpoints
3. **E2E Tests**: Required for critical user flows
4. **Coverage Target**: Minimum 80% code coverage

### Security Considerations

Given the sensitive nature of notarization (PII, legal documents), follow these practices:

1. **Data Protection**:
   - Encrypt all PII at rest and in transit
   - Use secure session management
   - Implement proper access controls (RBAC)
   - Never log sensitive data

2. **Authentication**:
   - Multi-factor authentication for notaries
   - Strong password requirements
   - Session timeout policies
   - Secure token storage

3. **Compliance**:
   - Follow state-specific RON regulations
   - Maintain audit trails for all actions
   - Implement document retention policies
   - HIPAA considerations where applicable

4. **Code Security**:
   - Validate all inputs
   - Use parameterized queries (no SQL injection)
   - Sanitize outputs (prevent XSS)
   - Keep dependencies updated

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read Before Modifying**: Always read existing files before making changes
2. **Understand Context**: Review related files to understand patterns and conventions
3. **Minimal Changes**: Make only necessary changes; avoid over-engineering
4. **Preserve Patterns**: Follow existing code patterns and conventions
5. **Security First**: Given RON compliance requirements, prioritize security

### Common Tasks

#### Adding a New API Endpoint

1. Define types in `src/shared/types/`
2. Create route handler in `src/api/routes/`
3. Implement business logic in `src/api/services/`
4. Add validation middleware
5. Write unit and integration tests
6. Update API documentation

#### Adding a New React Component

1. Create component file in appropriate directory
2. Follow existing component patterns
3. Include TypeScript props interface
4. Add unit tests with React Testing Library
5. Document props with JSDoc comments

#### Database Migrations

1. Create migration file with timestamp
2. Include both `up` and `down` migrations
3. Test migration locally before committing
4. Never modify existing migrations in production

### What to Avoid

- **Don't** commit sensitive data (API keys, credentials)
- **Don't** skip tests for "simple" changes
- **Don't** introduce new dependencies without justification
- **Don't** modify infrastructure files without review
- **Don't** bypass security measures for convenience
- **Don't** use `any` type in TypeScript without documentation

### Development Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test                 # All tests
npm run test:unit       # Unit tests only
npm run test:e2e        # E2E tests

# Linting and formatting
npm run lint            # Check for issues
npm run lint:fix        # Auto-fix issues
npm run format          # Format code

# Build
npm run build           # Production build

# Database
npm run db:migrate      # Run migrations
npm run db:seed         # Seed development data
npm run db:reset        # Reset database
```

## Key Architectural Decisions

### API Design

- RESTful API design principles
- Versioned endpoints (`/api/v1/...`)
- Consistent error response format:
  ```json
  {
    "error": {
      "code": "ERROR_CODE",
      "message": "Human readable message",
      "details": {}
    }
  }
  ```

### State Management

- Server state: React Query / TanStack Query
- Client state: Zustand or Redux Toolkit
- Form state: React Hook Form with Zod validation

### Error Handling

- Use custom error classes extending base `AppError`
- Centralized error handling middleware
- Structured logging with correlation IDs

## Compliance and Regulations

RON platforms must comply with various regulations:

- **MISMO Standards**: Mortgage Industry Standards Maintenance Organization
- **State RON Laws**: Varying by jurisdiction
- **ESIGN Act**: Electronic Signatures in Global and National Commerce Act
- **UETA**: Uniform Electronic Transactions Act

AI assistants should be aware of these requirements when implementing features that affect:
- Identity verification workflows
- Document handling and storage
- Audit trail generation
- Session recording and retention

## Getting Help

- Check existing documentation in `docs/`
- Review similar implementations in the codebase
- Reference API documentation for endpoint contracts
- Consult compliance documentation for regulatory questions

---

*This document should be updated as the codebase evolves. When adding new patterns, conventions, or architectural decisions, update this file to keep it current.*
