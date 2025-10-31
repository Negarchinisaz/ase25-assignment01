# Conventional Commits Git Hook (Java + Shell)

This repository provides a `commit-msg` Git hook that validates commit messages
against the **Conventional Commits** specification, implemented in Java + Shell,
with support for custom commit types.

## What this does
- Validates header: `type(optional-scope)!: short description`
- Enforces correct spacing between header, body, and footers
- Parses footers (`TOKEN: value` or `TOKEN #value`)
- Supports BREAKING CHANGE via `!` in header or `BREAKING CHANGE:` footer
- Custom commit types via `hook/scripts/commit-types.config`

## Requirements
- Git (Windows: use **Git Bash**)
- Java 21+ (`java -version`)

## Install (per clone)
```bash
git clone https://github.com/Negarchinisaz/ase25-assignment01.git
cd ase25-assignment01

# (Windows optional) keep LF endings for shell scripts
git config core.autocrlf false
git config core.eol lf

# install the hook into .git/hooks
bash scripts/install-hook.sh
