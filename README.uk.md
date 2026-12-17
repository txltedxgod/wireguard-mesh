# wireguard-mesh

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/wireguard-mesh/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/wireguard-mesh/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

CLI-генератор ключів Curve25519 та конфігурацій full-mesh мережі WireGuard (`*.conf`) на основі YAML-топології, написаний на **Go**.

## Ключові особливості

- **Чітка структура на Go** — основні компоненти зосереджені в `cmd/ (wgmesh)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Клієнт / Цілі] --> CORE[Основні пакети Go]
    CORE --> OUT[Метрики / Вивід]
```

## Структура проєкту

```text
cmd/ (wgmesh)
go.mod
go.sum
mesh.example.yaml
pkg/ (keys, mesh)
```

## Швидкий старт

```bash
go build ./...
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
