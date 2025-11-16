# CLAUDE.md - AI Assistant Guide for Cyclops

**Last Updated**: 2025-11-16
**Project Version**: v0.20.3
**Purpose**: Guide for AI assistants working with the Cyclops codebase

---

## Project Overview

**Cyclops** is an open-source, developer-friendly Kubernetes platform that simplifies Kubernetes complexity through an intuitive UI. It uses Helm charts to generate dynamic forms, enabling developers without deep Kubernetes knowledge to deploy and manage applications.

**Core Value Proposition**: Transform hours/days of YAML configuration into a few clicks while maintaining safety through validations.

### Key Information
- **License**: Apache 2.0
- **Language**: Go (backend), TypeScript/React (frontend)
- **Architecture**: Kubernetes operator + REST API + React UI
- **Repository Structure**: Monorepo with 4 main components
- **Community**: CNCF Landscape, Discord, active contributor base

---

## Repository Structure

```
/home/user/cyclops/
├── cyclops-ctrl/           # Backend Kubernetes Controller (Go)
│   ├── api/v1alpha1/       # CRD definitions (Module, TemplateStore, TemplateAuthRule)
│   ├── cmd/                # Main entry point
│   ├── config/             # Kubernetes configurations and CRD manifests
│   ├── internal/           # Internal packages
│   │   ├── controller/     # Kubernetes controllers
│   │   ├── handler/        # HTTP REST API handlers
│   │   ├── modulecontroller/
│   │   ├── prometheus/     # Metrics
│   │   ├── telemetry/      # PostHog telemetry
│   │   ├── integrations/   # External integrations
│   │   └── git/            # Git operations
│   └── pkg/                # Public packages
│       ├── auth/           # Authentication
│       ├── cluster/        # Kubernetes client
│       └── template/       # Template rendering
│
├── cyclops-ui/            # Frontend Web Application (React/TypeScript)
│   ├── src/
│   │   ├── components/    # React components
│   │   │   ├── pages/     # Page-level components
│   │   │   ├── form/      # Dynamic form components
│   │   │   ├── k8s-resources/
│   │   │   └── shared/
│   │   ├── routes/        # Route definitions
│   │   ├── types/         # TypeScript type definitions
│   │   └── utils/         # Utility functions
│   └── public/            # Static assets
│
├── cyctl/                 # CLI Tool (Go with Cobra)
│   ├── cmd/               # CLI commands
│   └── internal/          # Internal logic
│
├── web/                   # Documentation Site (Docusaurus)
│   ├── docs/              # Documentation pages
│   │   ├── installation/
│   │   ├── templates/
│   │   ├── mcp/
│   │   └── concepts/
│   ├── blog/              # 40+ blog posts
│   └── static/            # Static assets
│
├── install/               # Installation manifests
│   ├── cyclops-install.yaml
│   └── demo-templates.yaml
│
└── .github/workflows/     # CI/CD pipelines
```

---

## Core Technologies

### Backend (cyclops-ctrl)
- **Language**: Go 1.22
- **Framework**: Kubebuilder (Kubernetes operator framework)
- **Key Libraries**:
  - controller-runtime v0.18.4
  - client-go v0.30.1 (Kubernetes client)
  - Helm SDK v3.15.3
  - Gin v1.9.1 (HTTP framework)
  - go-git v5.11.0
  - Prometheus client
  - PostHog (telemetry)

### Frontend (cyclops-ui)
- **Language**: TypeScript 5.7
- **Framework**: React 18
- **UI Library**: Ant Design 5.14
- **Key Libraries**:
  - React Router v6
  - Axios (HTTP client)
  - Xterm.js (terminal)
  - React Ace (code editor)
  - Webpack 5 (bundler)

### CLI (cyctl)
- **Language**: Go
- **Framework**: Cobra
- **Distribution**: Homebrew

### Documentation (web)
- **Framework**: Docusaurus 3.0
- **Hosting**: GitHub Pages

---

## Key Concepts

### 1. Modules
**Definition**: A Module is a Cyclops-managed Kubernetes application.
- **CRD**: `Module` (api/v1alpha1/modules_types.go)
- **Purpose**: Represents an application deployed through Cyclops
- **Contains**: Template reference, values, target namespace
- **Managed By**: ModuleReconciler controller

### 2. Templates
**Definition**: Helm charts that define the structure and UI for applications.
- **Sources**: Git repositories, Helm repositories, OCI registries
- **Components**:
  - Helm chart with resources
  - values.yaml (default values)
  - values.schema.json (JSON schema for UI generation)
- **Location**: Can be public or private with authentication

### 3. Template Stores
**Definition**: Centralized repositories of templates.
- **CRD**: `TemplateStore` (api/v1alpha1/templatestore_types.go)
- **Purpose**: Manage collections of templates
- **Example**: MCP server template store

### 4. Template Auth Rules
**Definition**: Authentication credentials for accessing private templates.
- **CRD**: `TemplateAuthRule` (api/v1alpha1/templateauthrule_types.go)
- **Purpose**: Store credentials for private Git/OCI repositories
- **Types**: Username/password, SSH keys, tokens

### 5. MCP (Model Context Protocol)
**Definition**: Protocol enabling AI agents to interact with Cyclops.
- **Purpose**: Safe AI-driven Kubernetes management
- **Implementation**: Available as addon
- **Transport**: stdin and SSE supported
- **Location**: Recently added feature (v0.20.1+)

---

## Development Setup

### Prerequisites
- Go 1.22+
- Node.js 16+ and Yarn
- kubectl
- Access to a Kubernetes cluster (local or remote)
- Docker (for building images)

### Running Locally

#### Backend (cyclops-ctrl)
```bash
cd cyclops-ctrl
cp .env.example .env  # Configure environment
make install          # Install CRDs
make run             # Run controller locally
```

#### Frontend (cyclops-ui)
```bash
cd cyclops-ui
yarn install
yarn start           # Starts on http://localhost:3000
```

#### CLI (cyctl)
```bash
cd cyctl
go build -o cyctl
./cyctl --help
```

#### Documentation (web)
```bash
cd web
npm i -f
npm start           # Starts on http://localhost:3001
```

### Building

#### Controller
```bash
cd cyclops-ctrl
make build                    # Build binary
make docker-build            # Build Docker image
make manifests               # Generate CRDs
make generate                # Generate code
```

#### UI
```bash
cd cyclops-ui
yarn build                   # Production build
```

#### CLI
```bash
cd cyctl
go build
```

---

## Important File Locations

### Backend Key Files
- **CRD Definitions**: `cyclops-ctrl/api/v1alpha1/*_types.go`
- **Controllers**: `cyclops-ctrl/internal/controller/`
- **REST API**: `cyclops-ctrl/internal/handler/`
- **Template Rendering**: `cyclops-ctrl/pkg/template/render/render.go`
- **Kubernetes Client**: `cyclops-ctrl/pkg/cluster/k8sclient/`
- **Module Controller**: `cyclops-ctrl/internal/modulecontroller/module_controller.go`
- **Main Entry**: `cyclops-ctrl/cmd/main.go`

### Frontend Key Files
- **Main App**: `cyclops-ui/src/App.tsx`
- **Routes**: `cyclops-ui/src/routes.tsx`
- **Module Pages**: `cyclops-ui/src/components/pages/Modules/`
- **Form Components**: `cyclops-ui/src/components/form/`
- **K8s Resources**: `cyclops-ui/src/components/k8s-resources/`
- **API Client**: `cyclops-ui/src/utils/api/`
- **Type Definitions**: `cyclops-ui/src/types/`

### CLI Key Files
- **Commands**: `cyctl/cmd/*.go`
- **Main Entry**: `cyctl/main.go`

### Configuration Files
- **CRD Manifests**: `cyclops-ctrl/config/crd/bases/`
- **Install Manifest**: `install/cyclops-install.yaml`
- **Demo Templates**: `install/demo-templates.yaml`

---

## Common Tasks

### Adding a New CRD Field
1. Edit type definition in `cyclops-ctrl/api/v1alpha1/*_types.go`
2. Run `make generate` to update deepcopy methods
3. Run `make manifests` to update CRD manifests
4. Update controller logic in `cyclops-ctrl/internal/controller/`
5. Update API handlers if exposing via REST
6. Update UI components if displaying in frontend

### Adding a New API Endpoint
1. Add handler function in `cyclops-ctrl/internal/handler/`
2. Register route in `cyclops-ctrl/cmd/main.go`
3. Add corresponding API call in `cyclops-ui/src/utils/api/`
4. Use in React components

### Adding a New UI Component
1. Create component in `cyclops-ui/src/components/`
2. Add types in `cyclops-ui/src/types/` if needed
3. Use Ant Design components for consistency
4. Follow existing naming conventions

### Adding Documentation
1. Create/edit markdown in `web/docs/`
2. Update sidebar in `web/sidebars.js` if adding new section
3. Test locally with `npm start`
4. Ensure images are in `web/static/img/`

---

## Testing

### Backend Tests
```bash
cd cyclops-ctrl
make test                    # Run all tests
go test ./...               # Alternative
make envtest               # Run with envtest (K8s simulation)
```

### Frontend Tests
```bash
cd cyclops-ui
yarn test
```

### CLI Tests
```bash
cd cyctl
go test ./...
```

---

## CI/CD Pipeline

### Main Workflows (.github/workflows/)
- **ci.yml**: Main release pipeline
  - Tests all components
  - Validates CRD updates
  - Builds multi-platform Docker images
  - Updates install manifests
  - Creates GitHub releases
- **controller-test.yml**: Controller unit tests
- **ui-test.yml**: UI tests
- **cyctl-test.yml**: CLI tests
- **helm-chart-update.yml**: Helm chart automation
- **web.yaml**: Documentation deployment to GitHub Pages

### Release Process
1. Tests run on all components
2. Docker images built for amd64 and arm64
3. Installation manifests updated
4. GitHub release created with artifacts
5. Documentation deployed
6. Helm charts updated

---

## Code Conventions

### Backend (Go)
- Follow Go standard conventions
- Use kubebuilder markers for CRD generation
- Package structure: `internal/` for private, `pkg/` for public
- Error handling: Always check and wrap errors
- Logging: Use `logr` logger from controller-runtime

### Frontend (TypeScript/React)
- Functional components with hooks
- TypeScript strict mode
- Ant Design for UI components
- File naming: PascalCase for components, camelCase for utilities
- State management: React hooks (useState, useEffect)

### CLI (Go)
- Cobra framework for commands
- Commands in separate files under `cmd/`
- Config management via Viper (if applicable)

---

## Known TODOs and Technical Debt

### Files with TODO Comments (8 files)
1. `cyctl/cmd/serve.go` - Improvements needed
2. `cyctl/cmd/apply.go` - Feature enhancements
3. `cyclops-ctrl/pkg/template/render/render.go` - Rendering logic
4. `cyclops-ctrl/pkg/cluster/k8sclient/resources.go` - Resource handling
5. `cyclops-ctrl/internal/modulecontroller/module_controller.go` - Controller logic
6. Various API client files - Minor improvements

### Areas Needing Attention
- Template validation could be more comprehensive
- Error messages could be more user-friendly
- Some edge cases in module reconciliation
- WebSocket connection handling (recently improved)

---

## Roadmap

### High Priority (Next 6 months)
- [ ] Authentication system (secure login)
- [ ] Role-based access control (RBAC)
- [ ] GitOps integration (ArgoCD, Flux)

### Medium Priority (6-12 months)
- [ ] Kustomize support
- [ ] Customizable Module details pages
- [ ] Custom resource actions with CEL
- [ ] cyctl for Windows (Chocolatey)

### Completed
- [x] Private GitHub repository support
- [x] MCP (Model Context Protocol) integration
- [x] Template Store system
- [x] Template authentication rules
- [x] Addon system

---

## Recent Changes (v0.20.x)

### v0.20.3 (Latest)
- MCP server template store
- Blog post on agentic platforms for MCPs

### v0.20.2
- Port forwarding improvements
- MCP addon documentation

### v0.20.1
- MCP integration with addon support
- Demo videos for MCP

### v0.20.0
- Middleware proxy config for WebSockets
- Proxy upgrade headers
- Foundation for addon system

---

## Security Considerations

### Authentication
- Currently relies on Kubernetes RBAC
- Template authentication supports:
  - Username/password for Git/Helm
  - SSH keys for Git
  - Tokens for OCI registries
  - Stored in TemplateAuthRule CRD (base64 encoded)

### Telemetry
- PostHog integration for usage metrics
- Can be disabled via environment variables
- No sensitive data collected
- Used for product improvement

### Best Practices
- Always validate user input from UI forms
- Sanitize template values before rendering
- Use Kubernetes RBAC for access control
- Audit log for critical operations (planned)

---

## Debugging Tips

### Backend Debugging
- Check controller logs: `kubectl logs -n cyclops deployment/cyclops-ctrl`
- Verify CRDs are installed: `kubectl get crds | grep cyclops`
- Check Module status: `kubectl get modules -A`
- Look for reconciliation errors in controller logs

### Frontend Debugging
- Check browser console for errors
- Verify API connectivity: Network tab in DevTools
- Check REST API endpoint: `http://localhost:8080/api/v1alpha1/*`
- Component props with React DevTools

### CLI Debugging
- Use `--verbose` or `-v` flags (if implemented)
- Check kubeconfig context: `kubectl config current-context`
- Verify connectivity: `cyctl version`

---

## Integration Points

### Kubernetes
- Custom Resource Definitions (CRDs)
- Controller pattern with reconciliation loops
- Dynamic client for runtime resource discovery
- Watches for Module, TemplateStore, TemplateAuthRule

### Helm
- Template rendering via Helm SDK
- Support for Helm repositories
- Chart validation and linting
- Values schema for UI generation

### Git
- Clone repositories via go-git
- Support for HTTPS and SSH
- Credentials management
- Branch/tag/commit reference support

### OCI Registries
- Pull Helm charts from OCI registries
- Authentication support
- Compatible with Docker Hub, GHCR, etc.

### AI/LLM (MCP)
- Model Context Protocol server
- Safe AI-driven operations
- Structured tool interfaces
- Transport: stdin, SSE

---

## External Resources

### Documentation
- Website: https://cyclops-ui.com
- GitHub: https://github.com/cyclops-ui/cyclops
- Discord: https://discord.com/invite/8ErnK3qDb3

### Related Projects
- Templates: https://github.com/cyclops-ui/templates
- Helm Charts: Community-maintained

### Package Distributions
- Homebrew (cyctl): `brew install cyctl`
- Docker Hub: `cyclopsui/cyclops-ctrl`, `cyclopsui/cyclops-ui`
- Glasskube: Available as package
- Civo Marketplace: Listed

---

## Contributing Guidelines

### Before Contributing
1. Read CONTRIBUTING.md
2. Check existing issues and PRs
3. Join Discord for discussions
4. Review Code of Conduct

### PR Process
1. Fork repository
2. Create feature branch
3. Make changes with tests
4. Run linters and tests locally
5. Submit PR with clear description
6. Address review feedback

### Code Quality
- All tests must pass
- No linting errors
- CRD changes require validation
- UI changes need screenshots
- Breaking changes need documentation

---

## Troubleshooting Common Issues

### CRD Installation Fails
- Check Kubernetes version compatibility (requires 1.19+)
- Verify cluster permissions
- Ensure no conflicting CRDs

### Controller Won't Start
- Check RBAC permissions
- Verify kubeconfig
- Check resource limits
- Review environment variables

### UI Can't Connect to API
- Verify port-forward is running
- Check CORS configuration
- Validate REST API endpoint
- Check network policies

### Templates Not Loading
- Verify repository accessibility
- Check authentication credentials
- Validate template format
- Review TemplateAuthRule configuration

---

## Performance Considerations

### Backend
- Module reconciliation uses caching (ristretto)
- Template rendering cached per version
- Kubernetes client uses informers
- Rate limiting on API endpoints

### Frontend
- Code splitting with React lazy loading
- Ant Design tree-shaking
- Webpack optimizations
- API call debouncing

### Scalability
- Supports multiple namespaces
- Horizontal scaling of controller (with leader election)
- Efficient resource watching
- Memory limits: 128Mi (default)

---

## Useful Commands

### Development
```bash
# Backend
make install run              # Install CRDs and run controller
make test                     # Run tests
make manifests generate       # Regenerate CRDs and code

# Frontend
yarn start                    # Development server
yarn build                    # Production build
yarn test                     # Run tests

# CLI
go build                      # Build binary
go test ./...                # Run tests
```

### Deployment
```bash
# Install Cyclops
kubectl apply -f https://raw.githubusercontent.com/cyclops-ui/cyclops/v0.18.5/install/cyclops-install.yaml
kubectl apply -f https://raw.githubusercontent.com/cyclops-ui/cyclops/v0.18.5/install/demo-templates.yaml

# Access UI
kubectl port-forward svc/cyclops-ui 3000:3000 -n cyclops

# Check status
kubectl get pods -n cyclops
kubectl logs -n cyclops deployment/cyclops-ctrl
```

### Debugging
```bash
# Get modules
kubectl get modules -A

# Describe module
kubectl describe module <name> -n <namespace>

# Check CRDs
kubectl get crds | grep cyclops

# View controller logs
kubectl logs -n cyclops deployment/cyclops-ctrl -f
```

---

## Important Notes for AI Assistants

1. **Always preserve YAML formatting** when editing Kubernetes manifests
2. **Run `make manifests generate`** after modifying CRD types
3. **Update both backend and frontend** when adding new features
4. **Follow Kubernetes naming conventions** for resources
5. **Test changes locally** before committing
6. **Update documentation** for user-facing changes
7. **Consider backward compatibility** for CRD changes
8. **Use TypeScript strictly** in frontend code
9. **Add unit tests** for new functionality
10. **Check CI pipeline** passes before merging

---

## Version History

- **v0.20.3** (Current): MCP template store, agentic platform blog
- **v0.20.2**: Port forwarding improvements
- **v0.20.1**: MCP addon integration
- **v0.20.0**: WebSocket proxy improvements, addon system
- **v0.18.5**: Referenced in installation docs
- Earlier versions focused on core functionality, template system, and Helm integration

---

*This document is maintained for AI assistants (like Claude) working with the Cyclops codebase. Keep it updated as the project evolves.*
