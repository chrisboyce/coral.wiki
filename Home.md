Everything is TBD

# Coral 
A tool for managing polyglot monorepos.

## Design Philosophy
* Easily create reproducible environments while remaining agnostic to different languages and tooling through a system of plugins
* Projects are self contained in their own environments but can include in local dependencies
* Each project is buildable and runnable without polluting your local system
* No config other than your normal config files for your particular language/tools (cargo.toml, pyproject.toml, requirements.txt, package.json, etc.)
* Use template system for project generation
* Developer portal is a first class citizen 
* maybe (generate sparse checkout commands to only checkout what is necessary for a specified project)

## Proposed Commands

Commands are very similar to other build tools:

* `build` - build an artifact based on target artifact type
* `version`
* `update` - update coral
* `test`
* `cover` - test coverage
* `run` - run app
* `clean` - clean up generated files
* `fmt` - format code
* `check` - type check code
* `lint` - lint code
* `generate` - generate code if necessary
* `help`
* `deploy` - deploy based on deployment target (s3, ECR, etc.)
* `changed` - shows which projects/libraries have changed between current branch and main
* `dependencies` - shows which projects/libraries are a dependency of a specified project
* `dependees` - shows which projects/librares depend on a specified project
* `plugin` - subcommand for managing plugins
* `list` - list all projects/libraries and descriptions
* `add` - add project
* `remove` - remove project
* `docs` - generate docs to be used in developer portal
* `portal` - run developer portal
* `init` - start a new coral repo

## Proposed Project Types
* rust/cargo 🦀
* rust/python/maturin 🦀🐍
* python/conda 🐍
* python/poetry 🐍
* python/pip+virtualenv 🐍
* python/pipenv 🐍
* js/nodejs 🦏


## Proposed Build Artifacts
* docker image 🐋
* archive 📦
* executable
* wasm

## Proposed Deployment Targets

* cloud bucket (s3, gcs, azure blob) 🪣
* local fs
* docker/oci registry

![coral drawio (2)](https://user-images.githubusercontent.com/21273811/165672752-154639db-831b-485c-a0a6-2f6314014db3.png)


