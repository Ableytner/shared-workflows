# Overview

This repository contains Github Actions workflows shared across projects.

## Workflows

- `build-push.yml`: Builds and pushes a Docker image to GHCR with buildx and registry-backed layer caching, taking tags and labels from the caller.
- `deploy.yml`: Deploys a named service by calling the ablapi `/deploy` endpoint with the caller's ablapi credentials.
- `delete-untagged-images.yml`: Deletes untagged images from a GHCR package, deriving the package name from the caller's repository when not specified.
