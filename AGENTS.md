# license-tool

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/go.md`, `code/shell.md`.

## Commands

```bash
go vet ./... && go test ./... -race -cover && go build ./...
```

## Map

`cmd/` contains command entry points. `internal/model/` defines the shared license contract.

## Traps

Keep the model stable across readers and writers. Test header replacement on fixtures before applying changes to a checkout.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
