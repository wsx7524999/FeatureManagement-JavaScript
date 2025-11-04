# Contributing to Microsoft Feature Management for JavaScript

Thank you for your interest in contributing to Microsoft Feature Management for JavaScript! This document provides guidelines and instructions for setting up your development environment and contributing to the project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Building the Project](#building-the-project)
- [Running Tests](#running-tests)
- [Submitting Changes](#submitting-changes)
- [Contributor License Agreement](#contributor-license-agreement)

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Getting Started

Before you begin contributing, please:

1. Check existing [issues](https://github.com/wsx7524999/FeatureManagement-JavaScript/issues) to see if your bug or feature has already been reported
2. For new features, open an issue to discuss your idea before implementing
3. Fork the repository and create your branch from `main`

## Development Setup

### Prerequisites

- [Node.js](https://nodejs.org/) - LTS version recommended (see [Node.js release schedule](https://github.com/nodejs/release#release-schedule))
- [npm](https://www.npmjs.com/) - Comes with Node.js
- [Git](https://git-scm.com/)

### Clone the Repository

```bash
git clone https://github.com/wsx7524999/FeatureManagement-JavaScript.git
cd FeatureManagement-JavaScript
```

### Install Dependencies

The project is organized as a monorepo with multiple packages under the `src/` directory:

- `feature-management` - Core feature management library
- `feature-management-applicationinsights-browser` - Application Insights integration for browser
- `feature-management-applicationinsights-node` - Application Insights integration for Node.js

Install dependencies for each package:

```bash
# Install dependencies for the core package
cd src/feature-management
npm install

# Install dependencies for Application Insights packages
cd ../feature-management-applicationinsights-node
npm install

cd ../feature-management-applicationinsights-browser
npm install
```

### Install Example Dependencies (Optional)

If you want to run the examples:

```bash
# Console app example
cd examples/console-app
npm install

# Express app example
cd ../express-app
npm install

# Quote of the day example
cd ../quote-of-the-day
npm install
```

## Building the Project

### Build All Packages

Use the provided build script to build all packages:

```bash
./scripts/build-and-pack.sh
```

This script will:
1. Build the core `feature-management` package
2. Run tests for the core package
3. Build the Application Insights integration packages
4. Create `.tgz` packages for distribution

### Build Individual Packages

To build a specific package:

```bash
cd src/feature-management
npm run build
```

### Build Examples

```bash
cd examples/quote-of-the-day
npm run build
```

## Running Tests

### Run Tests for Core Package

```bash
cd src/feature-management
npm test
```

### Run Tests with Coverage

```bash
cd src/feature-management
npm run test:coverage
```

### Run Linting

```bash
cd src/feature-management
npm run lint
```

## Submitting Changes

### Creating a Pull Request

1. Create a new branch for your feature or bug fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and commit them with clear, descriptive commit messages:
   ```bash
   git add .
   git commit -m "Add feature: description of your changes"
   ```

3. Push your branch to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

4. Open a Pull Request against the `main` branch of the original repository

### Pull Request Guidelines

- Provide a clear description of the problem and solution
- Include relevant issue numbers (e.g., "Fixes #123")
- Ensure all tests pass
- Add tests for new features or bug fixes
- Update documentation as needed
- Follow the existing code style and conventions

## Contributor License Agreement

Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions provided by the bot. You will only need to do this once across all repos using our CLA.

## Questions or Problems?

If you have questions or run into problems:

- Check the [README.md](./README.md) for usage documentation
- See [GETTING_STARTED.md](./GETTING_STARTED.md) for setup instructions
- Review existing [issues](https://github.com/wsx7524999/FeatureManagement-JavaScript/issues)
- Create a new issue if you can't find an answer

## Thank You!

Your contributions to open source, large or small, make projects like this possible. Thank you for taking the time to contribute.
