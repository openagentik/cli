# @openagentik/cli

> The orchestrator. `npx openagentik init` to spin up an agency in 30 seconds.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: planned](https://img.shields.io/badge/status-planned-orange.svg)](#status)

The wizard CLI for the [openagentik stack](https://github.com/openagentik/stack). Designed to onboard non-coders in under 5 minutes.

## Status

**Planned.** Targeting Q3 2026. This repo exists so the BOM links resolve and so we can collect early feedback on the design.

## Planned commands

```bash
# Bootstrap a new agency from a template
npx openagentik init [template]
#   templates: solo-founder, small-team, agency-services, ecommerce, minimal
#   default: interactive wizard

# Add a pre-built agency from the catalog
npx openagentik add openagentik/companies/paperasse
npx openagentik add openagentik/companies/ostack

# Validate any agency
npx openagentik validate ./my-agency

# Run an agency (delegates to the configured engine)
npx openagentik run ./my-agency --engine paperclip
npx openagentik run ./my-agency --engine guilde
```

## Design principles

1. **Five-minute setup or it failed.** If a non-coder can't go from `init` to "first agent reply" in 5 minutes, the wizard isn't done.
2. **No hidden state.** Everything the CLI does is a file change you can see in `git status`. No global config in `~/.openagentik`. No telemetry.
3. **Engine-agnostic.** The CLI doesn't bundle a runtime — you pick (Paperclip, Guilde, your own). It hands off cleanly.
4. **Reproducible installs.** Every fetched agency pins a commit SHA in `.upstream.yaml`. Same input = same output, forever.

## Until it ships — manual install

You don't need this CLI to start. Today:

```bash
git clone https://github.com/openagentik/companies
cd companies/paperasse  # or ostack

# Validate
node ../scripts/validate-agentcompanies.js paperasse

# Drop into your runtime
# - Paperclip: https://github.com/paperclipai/paperclip
# - Guilde:    https://guilde.work
# - your own:  https://github.com/agencies-sh/spec
```

## Subscribe

Watch this repo with "Releases only" — first alpha when v0.1 ships.

License: MIT.
