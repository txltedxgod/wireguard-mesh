# wireguard-mesh

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/wireguard-mesh/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/wireguard-mesh/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

- **Full-Mesh Connectivity:** Automatically computes peer configurations for all nodes in the mesh topology.

## Highlights

- **Focused Go codebase** — structured around `cmd/ (wgmesh)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Client / Targets] --> CORE[Core Go Packages]
    CORE --> OUT[Metrics / Output]
```

## Project layout

```text
cmd/ (wgmesh)
go.mod
go.sum
mesh.example.yaml
pkg/ (keys, mesh)
```

## Quick start

```bash
go build ./...
```

## Testing

```bash
go vet ./...
go test -v -race ./...
```

## License

[MIT](LICENSE)
