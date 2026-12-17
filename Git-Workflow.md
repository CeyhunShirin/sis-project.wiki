# Git workflow

- `main`: released versions only. `develop`: integration branch.
- Work happens in `feature/<name>` branches created from `develop`.
- Every feature branch gets a pull request into `develop` with the self-review checklist and `Closes #n`.
- I review my own pull request and leave a review comment before merging.
- When `develop` is ready, a release pull request (`develop` -> `main`) is merged and the commit is tagged `v1.0`.
- Pushing a `v*` tag runs CI and pushes the image to Docker Hub.
