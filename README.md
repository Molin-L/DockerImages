# Docker Image CI/CD Pipeline

Automated CI/CD pipeline for building and deploying Docker images to multiple registries with multi-architecture support.

## Project Structure

```
.
├── .github/
│   ├── workflows/           # GitHub Actions workflow files
│   └── docker-images.json   # Image configuration file
├── src/
│   ├── types/              # TypeScript type definitions
│   ├── schemas/            # JSON schema for configuration validation
│   ├── config/             # Configuration management modules
│   ├── build/              # Build orchestration modules
│   ├── registry/           # Registry management modules
│   ├── detection/          # Change detection modules
│   └── cli/                # Local CLI tool modules
├── scripts/                # Build and utility scripts
├── dev/                    # Development Dockerfiles
├── devops/                 # DevOps related Dockerfiles
└── dist/                   # Compiled TypeScript output
```

## Configuration

The system uses `.github/docker-images.json` to configure which Docker images to build and where to deploy them. This file defines:

- **Images**: List of Docker images with their build specifications
- **Platforms**: Target architectures (amd64, arm64, etc.)
- **Registries**: Deployment destinations (DockerHub, private registries)
- **Global Settings**: Build timeouts, retry attempts, and parallel build limits

## Features

- **Multi-Architecture Builds**: Uses docker buildx for cross-platform image creation
- **Multiple Registry Support**: Deploy to DockerHub and private registries simultaneously
- **Change Detection**: Only builds images when Dockerfiles or configurations change
- **Pull Request Validation**: Build-only mode for PR validation without deployment
- **Local Development**: CLI tools for local testing and validation

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Build the project:
   ```bash
   npm run build
   ```

3. Validate configuration:
   ```bash
   npm run validate-config
   ```

## Configuration Schema

The configuration file follows a strict JSON schema located at `src/schemas/docker-images.schema.json`. This ensures all required fields are present and properly formatted.

### Example Configuration

```json
{
  "images": [
    {
      "name": "my-app",
      "dockerfilePath": "dev/app.Dockerfile",
      "platforms": [
        {"os": "linux", "arch": "amd64"},
        {"os": "linux", "arch": "arm64"}
      ],
      "registries": [
        {
          "type": "dockerhub",
          "repository": "myorg/my-app",
          "tags": ["latest", "v1.0"]
        }
      ]
    }
  ],
  "globalSettings": {
    "buildTimeout": 3600,
    "retryAttempts": 3,
    "parallelBuilds": 2
  }
}
```

## GitHub Variables Required

The following GitHub repository variables/secrets must be configured:

- `DOCKERHUB_USERNAME`: DockerHub username
- `DOCKERHUB_TOKEN`: DockerHub access token
- `PRIVATE_REGISTRY_URL`: Private registry URL (if using private registries)
- `PRIVATE_REGISTRY_USERNAME`: Private registry username
- `PRIVATE_REGISTRY_PASSWORD`: Private registry password

## Development

- `npm run dev`: Watch mode for TypeScript compilation
- `npm run test`: Run test suite
- `npm run lint`: Run ESLint