# GitHub Packages Publishing for alliedtelesis-labs-nz

This document explains how to publish the angular-output-target package to GitHub Packages under the `@alliedtelesis-labs-nz` namespace for testing purposes.

## Overview

The angular package has been configured to publish to GitHub Packages under the `@alliedtelesis-labs-nz` namespace. This allows for testing package distribution within the alliedtelesis-labs-nz organization.

## Package Configuration

The `packages/angular/package.json` has been updated with:
- Package name: `@alliedtelesis-labs-nz/angular-output-target`
- GitHub Packages registry configuration
- Repository URL pointing to alliedtelesis-labs-nz organization

## Workflow: Publish Angular to GitHub Packages

**File**: `.github/workflows/publish-github-packages.yml`

### Manual Trigger

This workflow uses `workflow_dispatch` which means it must be triggered manually from the GitHub Actions tab.

### Inputs

- **tag**: Distribution tag (`latest`, `next`, or `test`)
- **version-type**: How to bump the version (`patch`, `minor`, `major`, `prepatch`, `preminor`, `premajor`, `prerelease`)
- **preid**: Prerelease identifier for prerelease versions (`alpha`, `beta`, `rc`, `test`)

### Process

1. The workflow builds the angular package using the existing build process
2. Versions the package according to the specified version type
3. Publishes to GitHub Packages under the alliedtelesis-labs-nz organization

## Usage

1. Go to the GitHub repository
2. Navigate to Actions tab
3. Select "Publish Angular to GitHub Packages" workflow
4. Click "Run workflow"
5. Fill in the required parameters:
   - Choose appropriate tag (recommend `test` for initial testing)
   - Select version bump type
   - Add preid if using prerelease versions
6. Click "Run workflow"

## Installing Published Package

Once published, the package can be installed from GitHub Packages:

```bash
# Configure npm to use GitHub Packages for @alliedtelesis-labs-nz scope
npm config set @alliedtelesis-labs-nz:registry https://npm.pkg.github.com

# Install the package
npm install @alliedtelesis-labs-nz/angular-output-target
```

## Authentication for Installation

To install packages from GitHub Packages, users need to authenticate:

1. Create a Personal Access Token with `read:packages` permission
2. Configure npm:
   ```bash
   npm config set //npm.pkg.github.com/:_authToken YOUR_TOKEN
   ```

## Notes

- The package is permanently configured for the alliedtelesis-labs-nz namespace
- This setup is specifically for testing under the alliedtelesis-labs-nz organization
- All builds and tests work with the new package name
- The workflow is focused solely on the angular package
