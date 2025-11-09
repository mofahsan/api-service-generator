# API Service Generator

A TypeScript-based code generator that automatically creates API service layers from YAML build configurations. This tool generates validation schemas and API services compatible with ONDC (Open Network for Digital Commerce) specifications.

## Overview

The API Service Generator reads YAML build configuration files and generates a complete automation API service with:
- L0 JSON schemas for data validation
- L1 validation logic
- Pre-configured Express.js service structure
- Environment configuration
- Redis integration setup

## Features

- **Automated Code Generation**: Generates TypeScript validation code from YAML specifications
- **ONDC Compatibility**: Built specifically for ONDC protocol implementations
- **Schema Generation**: Automatically creates L0 and L1 validation schemas
- **Template-Based**: Uses predefined templates for consistent service structure
- **Docker Support**: Includes Docker and Docker Compose configurations
- **Development Mode**: Hot-reload support with nodemon and concurrent TypeScript compilation

## Prerequisites

- Node.js 18 or higher
- npm or yarn
- Docker and Docker Compose (for containerized deployment)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd api-service-generator
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
cp .env.example .env
```

Edit the `.env` file with your configuration values.

## Configuration

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Application Settings
NODE_ENV=development
PORT=3000

# ONDC Configuration
SIGN_PRIVATE_KEY=<your-private-key>
SUBSCRIBER_ID=<your-subscriber-id>
UKID=<your-ukid>
ONDC_ENV=staging  # staging, preprod, or prod
SUBSCRIBER_URL=<your-subscriber-url>

# Redis Configuration
REDIS_USERNAME=<redis-username>
REDIS_HOST=<redis-host>
REDIS_PASSWORD=<redis-password>
REDIS_PORT=6379

# Service URLs
MOCK_SERVICE_URL=<mock-service-url>
DATA_BASE_URL=<database-url>
API_SERVICE_URL=<api-service-url>
```

### Build Configuration

Place your YAML build configuration file at:
```
src/config/build.yaml
```

The build configuration should follow the ONDC specification format with `x-validations` sections.

## Usage

### Development Mode

Run the generator in development mode with hot-reload:

```bash
npm run dev
```

This will:
1. Compile TypeScript files in watch mode
2. Automatically restart the service on file changes

### Production Build

Build and run the generator:

```bash
npm run build
npm start
```

### Docker Deployment

#### Standard Deployment

```bash
docker-compose up -d
```

#### Variable-based Deployment

```bash
docker-compose -f docker-compose-var.yml up -d
```

## Project Structure

```
api-service-generator/
├── src/
│   ├── config/           # YAML build configurations
│   ├── utils/            # Utility functions
│   │   ├── yaml-utils.ts # YAML parsing and dereferencing
│   │   ├── fs-utilts.ts  # File system operations
│   │   └── env-file.ts   # Environment file generation
│   └── index.ts          # Main entry point
├── template/
│   └── automation-api-service/  # Service template
├── build-output/         # Generated service output (created at runtime)
├── generated/            # Temporary generated files (deleted after build)
├── Dockerfile
├── docker-compose.yml
├── docker-compose-var.yml
├── package.json
└── tsconfig.json
```

## How It Works

1. **Load Configuration**: Reads and parses the `build.yaml` file
2. **Dereference YAML**: Resolves all YAML references and creates a complete schema
3. **Generate Validations**: Creates L1 validation code using the ONDC code generator
4. **Generate Schemas**: Creates L0 JSON schemas
5. **Create Environment**: Generates `.env` file with domain and version information
6. **Copy Templates**: Copies the automation API service template
7. **Move Generated Files**: Places generated validations and schemas in the correct locations
8. **Cleanup**: Removes temporary generated files

### Code Generation Flow

```mermaid
graph TD
    A[Read build.yaml] --> B[Parse & Dereference YAML]
    B --> C[Initialize ConfigCompiler]
    C --> D[Generate L1 Validations]
    C --> E[Generate L0 Schemas]
    D --> F[Copy Template Service]
    E --> F
    F --> G[Move Generated Files to Service]
    G --> H[Create Environment File]
    H --> I[Cleanup Temporary Files]
    I --> J[Ready to Deploy Service]
```

## Scripts

- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Run the compiled generator
- `npm run dev` - Run in development mode with hot-reload
- `npm test` - Run tests (currently not implemented)

## Output

The generator creates a complete API service in the `build-output/automation-api-service/` directory with:

```
build-output/automation-api-service/
├── src/
│   └── validations/
│       ├── L0-schemas/      # JSON schemas
│       └── L1-validation/   # Validation logic
├── .env                     # Environment configuration
└── [other service files from template]
```

## Dependencies

### Production Dependencies
- `@apidevtools/json-schema-ref-parser` - YAML/JSON reference resolution
- `dotenv` - Environment variable management
- `fs-extra` - Enhanced file system operations
- `js-yaml` - YAML parsing
- `ondc-code-generator` - ONDC-specific code generation

### Development Dependencies
- `typescript` - TypeScript compiler
- `ts-node` - TypeScript execution
- `nodemon` - File watcher for development
- `concurrently` - Run multiple commands concurrently
- Type definitions for Node.js, fs-extra, and js-yaml

## Docker Configuration

### Multi-stage Build

The Dockerfile uses a multi-stage build process:

1. **Builder Stage**: Installs dependencies, builds the generator, and runs it to create the service
2. **Production Stage**: Copies only the generated service and prepares it for deployment

### Environment Variables in Docker

Environment variables can be passed via:
- `.env` file (loaded by docker-compose)
- Environment variable substitution in docker-compose.yml
- Docker run command with `-e` flags

## Customization

### Modifying the Domain

Edit the domain parameter in `src/index.ts`:

```typescript
await createApiServiceLayer("ONDC:TRV11");  // Change this value
```

### Adding Custom Templates

Place your custom service templates in the `template/` directory and update the copy paths in the `moveRelevantFiles()` function.

## Troubleshooting

### Common Issues

1. **Missing build.yaml**: Ensure `src/config/build.yaml` exists with valid ONDC configuration
2. **Environment variables not loaded**: Check that `.env` file exists and is properly formatted
3. **Permission errors**: Ensure the application has write permissions for `generated/` and `build-output/` directories
4. **Redis connection issues**: Verify Redis configuration and network connectivity

### Debug Mode

Enable detailed logging by setting:
```env
NODE_ENV=development
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

ISC

## Author

extedcouD

## Version

0.0.1
