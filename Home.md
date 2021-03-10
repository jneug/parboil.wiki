# Parboil - Project Boilerplate Generator

## Introduction

## Commands

## General options

## install / uninstall

```bash
boil install <source> [templatename]
```

Options:
- `-f`
- `-d`

To delete a package from the local repository use the `uninstall` command. This will simply remove the template directory and its content from the repository.

```bash
boil uninstall <templatename>
```

## use

```bash
boil use <templatename> [outdir]
```

Options:
- `-v <key> <value>`
- `--hard`

## list

```bash
boil list
boil list -p
```

## update

The `update` command attempts to update the template from its original source. 

*This will only work for templates installed with `boil install`, not for templates copied manually to the local repository.*

```bash
boil update <templatename>
```

Templates downloaded from GitHub will be updated by resetting and pulling the repository.

**Updating will overwrite any local changes!** If you want to keep those, you should create your own custom copy.

On install Parboil places a `.parboil` file inside the template directory that holds some meta information about the template. 

## How to write templates

