# Agent instructions

Repository guidance for AI coding agents. Read [REVIEW.md](REVIEW.md) before
you change code or review a pull request; it is the review contract for this
repo: invariants, high-risk paths, and the AI self-review workflow.

## Commands

- `go test ./...` - run the unit tests. They compare generator output against
  the golden fixtures in `fixtures/_generated/`.
- `buf build -o fixtures/image.bin` - rebuild the descriptor set used by the
  tests after changing `fixtures/tasks.proto` or
  `s12/protobuf/ratelimit/annotations.proto`.
- `buf generate` - regenerate the Go annotations package and fixture messages.
- `golangci-lint run` and `pre-commit run -a` - run the linters configured in
  `.golangci.yml` and `.pre-commit-config.yaml` (`yamllint -s`, `gofmt`,
  generic file hooks).

## Before opening a pull request

1. Read [REVIEW.md](REVIEW.md) and check the diff against its invariants and
   high-risk paths. Call out any high-risk path the diff touches in the PR
   description.
2. If you changed generator code or templates, regenerate the fixtures in
   `fixtures/_generated/` and update the tests in the same change.
3. Run `go test ./...` and `pre-commit run -a` (or the individual linters) and
   record the commands and results in the PR testing section.
4. Self-review with CodeRabbit (local CLI/plugin or `@coderabbitai review` on
   a draft) or a careful read against `REVIEW.md`, fix findings, and fill in
   the PR template checklist.
5. Resolve every CodeRabbit and Mitti AI Review comment before asking for
   human review; reply when you disagree instead of silently resolving. AI
   checks are advisory and a human code owner must still approve.
