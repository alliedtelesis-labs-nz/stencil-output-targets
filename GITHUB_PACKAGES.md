# GitHub Packages Publishing for alliedtelesis-labs-nz

This document explains how to publish the angular-output-target package to GitHub Packages under the `@alliedtelesis-labs-nz` namespace for testing purposes.

## Overview

A new GitHub Actions workflow has been created to publish packages to GitHub Packages instead of NPM. This allows for testing package distribution within the alliedtelesis-labs-nz organization.

## Workflow: Publish to GitHub Packages

**File**: `.github/workflows/publish-github-packages.yml`

### Manual Trigger

This workflow uses `workflow_dispatch` which means it must be triggered manually from the GitHub Actions tab.

### Inputs

- **package**: Choose which package to publish (currently only `angular` is supported)
- **tag**: Distribution tag (`latest`, `next`, or `test`)
- **version-type**: How to bump the version (`patch`, `minor`, `major`, `prepatch`, `preminor`, `premajor`, `prerelease`)
- **preid**: Prerelease identifier for prerelease versions (`alpha`, `beta`, `rc`, `test`)

### Process

1. The workflow builds the angular package using the existing build process
2. Temporarily modifies `package.json` to:
   - Change package name from `@stencil/angular-output-target` to `@alliedtelesis-labs-nz/angular-output-target`
   - Configure GitHub Packages registry
   - Update repository information
3. Versions the package according to the specified version type
4. Publishes to GitHub Packages under the alliedtelesis-labs-nz organization
5. Restores the original `package.json` file

## Usage

1. Go to the GitHub repository
2. Navigate to Actions tab
3. Select "Publish to GitHub Packages" workflow
4. Click "Run workflow"
5. Fill in the required parameters:
   - Select `angular` as the package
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

- The original package configuration remains unchanged
- This setup is specifically for testing under the alliedtelesis-labs-nz namespace
- The workflow preserves the original `package.json` after publishing
- All builds and tests continue to use the original configuration
