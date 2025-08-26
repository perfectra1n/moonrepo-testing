# Moon Monorepo - Todo App

A proof-of-concept monorepo using [Moon](https://moonrepo.dev) v1.39.4 with a Rust backend and TypeScript/React frontend.

## 📁 Project Organization

```
.
├── apps/
│   ├── backend/          # Rust API server
│   │   ├── src/         # Rust source code
│   │   ├── Cargo.toml   # Rust dependencies
│   │   └── moon.yml     # Moon project config
│   └── frontend/        # React TypeScript app
│       ├── src/         # React components & logic
│       ├── package.json # Node dependencies
│       ├── vite.config.ts # Vite configuration
│       └── moon.yml     # Moon project config
├── .moon/               # Moon workspace configuration
│   ├── workspace.yml    # Workspace settings
│   └── toolchain.yml    # Tool versions (Node, Rust)
├── package.json         # Root workspace scripts
└── README.md           # This file
```

### Moon Configuration
- **Workspace**: Configured to auto-discover projects in `apps/*` and `packages/*`
- **Toolchain**: Manages Node.js 22.13.1 and Rust 1.84.0 versions
- **Tasks**: Each project has its own tasks defined in `moon.yml`
- **Dependencies**: Moon handles inter-project dependencies and task orchestration

## 🚀 Getting Started

### Prerequisites
```bash
# Install Moon (if not already installed)
curl -fsSL https://moonrepo.dev/install/moon.sh | bash -s 1.39.4
export PATH="$HOME/.moon/bin:$PATH"

# Verify installation
moon --version  # Should show 1.39.4
```

### Initial Setup
```bash
# Clone the repository
git clone <repository-url>
cd moonrepo-testing

# Moon will automatically install the correct Node.js and Rust versions
# when running tasks for the first time
```

## 💻 Development

### Run Both Apps Concurrently
```bash
# Start both backend and frontend in watch mode
moon run backend:dev &
moon run frontend:dev
```

### Run Individual Apps
```bash
# Backend only (API server on http://localhost:3000)
moon run backend:dev

# Frontend only (UI on http://localhost:5173)
moon run frontend:dev
```

### Development Commands
```bash
# View all available tasks
moon task list

# Run specific tasks
moon run backend:check    # Type check Rust code
moon run backend:lint     # Run Clippy linter
moon run backend:format   # Format with rustfmt
moon run frontend:typecheck # TypeScript type checking
moon run frontend:lint    # ESLint checking

# Run tasks across all projects
moon run :build          # Build all projects
moon check --all         # Run all checks
```

## 🧪 Testing

### Backend Testing
```bash
# Run Rust tests
moon run backend:test

# Run with coverage (if configured)
cargo tarpaulin --workspace
```

### Frontend Testing
```bash
# Run React tests (configure in package.json first)
npm test --prefix apps/frontend

# Run E2E tests (if configured)
npm run test:e2e --prefix apps/frontend
```

### Integration Testing
```bash
# Start both services for integration tests
moon run backend:dev &
BACKEND_PID=$!
moon run frontend:dev &
FRONTEND_PID=$!

# Run your integration test suite here
# ...

# Cleanup
kill $BACKEND_PID $FRONTEND_PID
```

## 📦 Building for Production

### Build All Projects
```bash
# Build everything with Moon's dependency graph
moon run :build

# This creates:
# - apps/backend/target/release/todo-backend (optimized binary)
# - apps/frontend/dist/ (production-ready static files)
```

### Build Individual Projects
```bash
# Backend release build
moon run backend:build
# Output: apps/backend/target/release/todo-backend

# Frontend production build
moon run frontend:build
# Output: apps/frontend/dist/
```

## 🚢 Deployment

### Docker Deployment

Create a `Dockerfile` for each app:

**Backend Dockerfile** (`apps/backend/Dockerfile`):
```dockerfile
FROM rust:1.84 as builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release

FROM debian:bookworm-slim
COPY --from=builder /app/target/release/todo-backend /usr/local/bin/
EXPOSE 3000
CMD ["todo-backend"]
```

**Frontend Dockerfile** (`apps/frontend/Dockerfile`):
```dockerfile
FROM node:22-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
```

### Deployment Options

#### 1. Traditional Server
```bash
# Build
moon run :build

# Deploy backend
scp apps/backend/target/release/todo-backend server:/opt/todo/
ssh server 'systemctl restart todo-backend'

# Deploy frontend
rsync -av apps/frontend/dist/ server:/var/www/todo/
```

#### 2. Container Orchestration
```bash
# Build and push images
docker build -f apps/backend/Dockerfile -t todo-backend:latest apps/backend
docker build -f apps/frontend/Dockerfile -t todo-frontend:latest apps/frontend

# Deploy with docker-compose or Kubernetes
docker-compose up -d
# or
kubectl apply -f k8s/
```

#### 3. Platform-as-a-Service
```bash
# Vercel/Netlify for frontend
cd apps/frontend
vercel deploy

# Fly.io/Railway for backend
cd apps/backend
fly deploy
```

## 🔧 Moon Workspace Management

### Dependency Graph
```bash
# Visualize project dependencies
moon project-graph

# Check specific project info
moon project backend
moon project frontend
```

### Cache Management
```bash
# Clean Moon's cache
moon clean

# Clean specific project
moon clean backend
```

### CI/CD Integration
```yaml
# Example GitHub Actions workflow
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Moon
        run: |
          curl -fsSL https://moonrepo.dev/install/moon.sh | bash -s 1.39.4
          echo "$HOME/.moon/bin" >> $GITHUB_PATH
      - name: Run checks
        run: moon check --all
      - name: Build
        run: moon run :build
```

## 📊 Monitoring & Observability

### Development
```bash
# Watch Moon task execution
moon run backend:dev --log debug

# Monitor file changes
moon run frontend:dev --affected
```

### Production
- Backend logs: Check stdout/stderr from the Rust binary
- Frontend: Use browser DevTools and monitoring services
- Use Moon's built-in telemetry for build insights

## 🛠️ Troubleshooting

### Common Issues

1. **Port conflicts**
   ```bash
   # Change backend port in apps/backend/src/main.rs
   # Change frontend port in apps/frontend/vite.config.ts
   ```

2. **Moon cache issues**
   ```bash
   moon clean --cache
   ```

3. **Dependency conflicts**
   ```bash
   # Reset and reinstall
   rm -rf node_modules apps/*/node_modules
   rm -rf target apps/*/target
   moon install
   ```

## 📚 API Reference

### Backend Endpoints

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | `/` | API info | - | `"Todo Backend API"` |
| GET | `/todos` | List all todos | - | `[{id, title, completed}]` |
| POST | `/todos` | Create todo | `{title: string}` | `{id, title, completed}` |
| DELETE | `/todos/:id` | Delete todo | - | `204 No Content` |
| POST | `/todos/:id/toggle` | Toggle completion | - | `200 OK` |

## 🔗 Useful Links

- [Moon Documentation](https://moonrepo.dev/docs)
- [Moon Configuration Reference](https://moonrepo.dev/docs/config/workspace)
- [Axum Web Framework](https://github.com/tokio-rs/axum)
- [Vite Documentation](https://vite.dev)
- [React Documentation](https://react.dev)

## 📝 License

MIT