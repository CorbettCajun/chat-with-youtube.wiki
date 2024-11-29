# Development Setup Guide

## Prerequisites

### Required Software

- Node.js (v18 or higher)
- Docker Desktop
- Git
- Visual Studio Code (recommended)

### API Keys

- OpenAI API Key
- Pinecone API Key
- YouTube Data API Key

## Local Development Setup

1. **Clone the Repository**

   ```bash
   git clone https://github.com/CorbettCajun/chat-with-youtube.git
   cd chat-with-youtube
   ```

2. **Install Dependencies**

   ```bash
   npm install
   ```

3. **Environment Configuration**

   ```bash
   # Copy example environment file
   cp .env.example .env.local
   
   # Edit .env.local with your API keys
   code .env.local
   ```

4. **Start Development Environment**

   ```bash
   # Start development containers
   docker compose -f docker-compose.dev.yml up -d
   
   # Start development server
   npm run dev
   ```

## Development Tools

### Code Quality Tools

- ESLint for code linting
- Prettier for code formatting
- TypeScript for type checking
- Jest for testing

### VS Code Extensions

- ESLint
- Prettier
- Docker
- GitLens
- Markdown All in One

### Database Tools

- Pinecone Console for vector database management
- Redis Commander for cache inspection

## Testing

### Unit Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- src/tests/youtube.test.ts

# Run tests in watch mode
npm test -- --watch
```

### Integration Tests

```bash
# Run integration tests
npm run test:integration
```

### End-to-End Tests

```bash
# Run E2E tests
npm run test:e2e
```

## Debugging

### VS Code Debug Configuration

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Next.js",
      "program": "${workspaceFolder}/node_modules/next/dist/bin/next",
      "args": ["dev"],
      "cwd": "${workspaceFolder}",
      "console": "integratedTerminal"
    }
  ]
}
```

### Common Debug Points

1. YouTube API Integration
2. Vector Database Operations
3. Chat Processing Pipeline
4. Worker Pool Management

## Development Workflow

1. **Create Feature Branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write code
   - Add tests
   - Update documentation

3. **Local Testing**
   - Run unit tests
   - Run integration tests
   - Manual testing

4. **Submit Changes**
   - Commit with clear message
   - Push to GitHub
   - Create pull request

## Best Practices

### Code Style

- Follow TypeScript best practices
- Use ESLint and Prettier
- Write meaningful comments
- Keep functions small and focused

### Git Workflow

- Use feature branches
- Write clear commit messages
- Keep PRs focused and small
- Review code before pushing

### Testing Guidelines

- Write tests for new features
- Maintain test coverage
- Use meaningful test descriptions
- Mock external services

### Documentation

- Update README when needed
- Document API changes
- Add JSDoc comments
- Keep Wiki up to date

## Troubleshooting

### Common Issues

1. **Docker Issues**

   ```bash
   # Reset Docker environment
   docker compose down -v
   docker compose up -d
   ```

2. **Node.js Issues**

   ```bash
   # Clear node modules
   rm -rf node_modules
   npm install
   ```

3. **API Key Issues**
   - Verify keys in .env.local
   - Check API quotas
   - Validate key permissions

### Getting Help

- Check existing issues
- Search documentation
- Ask in discussions
- Create detailed bug reports
