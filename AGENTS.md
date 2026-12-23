# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Write secret charsets as comma-separated ranges** (`'a-z,A-Z,0-9'`): `utils.getDefaultString({ charset: 'a-zA-Z0-9' })` type-checks and throws at runtime.
