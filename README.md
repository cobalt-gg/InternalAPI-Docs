# Cobalt backend documentation

Mintlify documentation for the Cobalt backend. The architecture guides and `openapi.yaml` are a snapshot of backend commit `0c9fa9102b980e4df68ce8486082e8a7e1e692b1`. This repository is public: never commit credentials or private user data.

## Update

After a backend change, review the relevant guides, regenerate the backend OpenAPI contract with `go test ./internal/app -run OpenAPI -update`, compare `api/openapi.yaml` with this repository's enriched `openapi.yaml`, preserve and review the documentation-side additions, and update the snapshot commit in the introduction and this file. The generated contract does not yet describe every request or response body.

## Validate

```bash
npx mint@latest validate
npx mint@latest broken-links
```

For local authoring, run `npx mint@latest dev`. A connected Mintlify site deploys when its configured Git branch is pushed; a Git push alone does not prove a site is connected or deployed.
