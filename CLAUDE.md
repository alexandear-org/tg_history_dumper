# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Writing style

- Уникай використання тексту в дужках: такий текст погано читається.

## Commands

```sh
go build
go vet ./...
go test ./...
go test -run TestName ./...
```

Running the tool:

```sh
go run . -list-chats
go run .                               # dump according to config.json
go run . -preview-http localhost:8000  # browse an existing dump
```

Every mode, including the offline preview, parses `config.json` first and exits without `app_id` and `app_hash`.

## Architecture

A Telegram client that dumps chat history to local files, built on `github.com/3bl3gamer/tgclient`. It is a single `package main`. The module path is still the upstream `github.com/3bl3gamer/tg_history_dumper`.

- `main.go` parses flags, applies them over the config and dispatches to a mode. The default mode loads chats and fetches only messages and stories newer than the last saved ID.
- `tg.go` wraps the MTProto calls and converts TL objects, including locating downloadable media.
- `config.go` implements the rule language behind `history`, `media`, `stories` and `history_limit`: nested filters matched against a chat and optionally a file. Everything is rejected by default. The rule syntax is documented in `README.md`.
- `saver.go` owns the on-disk format behind the `HistorySaver` interface and the readers for it.
- `preview.go` is the HTTP viewer. Its templates and static files are embedded with `go:embed`.

## Data format

Messages are JSON Lines in `<out_dir>/<id>_<title>`. Directories and files are matched by ID only and renamed when the title changes. Each object has its TL type name in `"_"`. Readers work with these as `map[string]any`, so numbers arrive as `float64` while 64-bit IDs are strings.

`users` and `chats` files are append-only: the last record for an ID wins.

Edits and deletions of already saved messages are not detected.

## Local data

- `history*/`, `config*.json` and `*.session` are gitignored. They hold private chat data and credentials.
- This repository holds only raw and parsed Telegram data plus the dumper. Year-in-review pages and reports are built in `alexandear/golangua-2026-wrapped`, which reads the `history*/` directories.
