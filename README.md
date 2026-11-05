
# Generalized Policy Management

This repository contains research materials on models and languages to describe policy management -- in particular the messages involved in negotiation processes for access and usage policies.

## About this repo

### Structure

The contents of this repo are structured as follows:

- [./brainstorms/](./brainstorms/) contains working documents (summaries, comparisons, sketches ...);
- [./paper/](./paper/) contains the initial draft of a paper on a general model;
- [./paper/](./paper/) contains the initial drafts of a set of specifications for the general model;
- [./mappings/](./mappings/) contains several technical mappings of different models and languages to the general one.

### Tooling

All dependencies are managed my Mise, which can be installed by running `curl https://mise.run | sh` (or via any of the other [installation methods](https://mise.jdx.dev/installing-mise.html#installation-methods)).

The necessary tooling, specified in [./.mise.toml](./.mise.toml), is then set up by running `mise bootstrap`.
