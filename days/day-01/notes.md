# Day 1 – ClaimDesk Docker Production Readiness

## 1. Docker image size and non-root user

- Original image: `claimdesk:before`
- Original image size: **456 MB**
- Improved image: `claimdesk:day1`
- Improved image size: **68.9 MB**
- Image size reduction: **387.1 MB (approximately 84.9%)**
- Non-root user verification command: `docker run --rm claimdesk:day1 whoami`
- Output: `appuser`

The improved Dockerfile uses a multi-stage build with `python:3.12-slim-bookworm`. It installs Python dependencies in the builder stage and copies the virtual environment into the runtime stage. The application runs as the non-root user `appuser`.

## 2. Docker Hub image

- Docker Hub repository: `ksuchita/claimdesk`
- Image tag: `day1`
- Full image name: `ksuchita/claimdesk:day1`
- Push result: Successful. Docker Hub returned a SHA-256 image digest.

## 3. Additional notes

- Created a `.dockerignore` file to exclude `.git`, `tests/`, `k8s/`, `__pycache__/`, and `*.pyc` from the Docker build context.
- Verified that the improved image builds successfully.
- Verified that the container runs commands as `appuser`.
- The improved image was pushed to Docker Hub.
