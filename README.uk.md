# wireguard-mesh

[English](README.md) · [Українська](README.uk.md)

CLI-генератор ключів Curve25519 та конфігурацій full-mesh мережі WireGuard (`*.conf`) на основі YAML-топології, написаний на **Go**.

---

## Швидкий старт

```bash
# Згенерувати пару ключів WireGuard
go run cmd/wgmesh/main.go genkey

# Згенерувати конфігурації вузлів із топології
go run cmd/wgmesh/main.go generate -config=mesh.example.yaml -out=./configs
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
