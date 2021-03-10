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
The `list` command will show all available project templates in the local repository.

```bash
~$ boil list
[i] Listing templates in ~/.config/parboil/templates.

    ⎪     name     ⎪         created          ⎪         updated          ⎪
    |--------------⎪--------------------------⎪--------------------------|
    | pbt          | Sun Mar  7 16:25:00 2021 | Tue Mar  9 08:36:10 2021 |
    | test         | Wed Mar 10 14:33:42 2021 |                    never |
```

Add the `-p` flag to just list the templates one per line.

```bash
~$ boil list -p
pbt
test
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

