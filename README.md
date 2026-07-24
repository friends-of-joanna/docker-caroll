# Docker-Caroll
A gaggle of scripts inside a docker container that just wants to help you build `perfect-dark` and `gepdexplorer`

## Setup

The `pd` wrapper itself has no dependencies beyond docker, git, and a recent python version.

Dependencies for this project and perfect-dark will be downloaded and contained within the docker image.


``` bash
git clone git@gitlab.com:NeonNyan/docker-caroll.git ~/src/docker-caroll
cd ~/src/docker-caroll
make # build the docker image
echo 'export PATH="$HOME/src/docker-caroll:$PATH"' >> ~/.profile

```
### required environment variables

``` bash
# Perfect Dark tools
export PATH=$PATH:${HOME}/src/docker-caroll/bin
export PATH="$PATH:$HOME/src/pdtools/bin"


# decomp. docker-caroll uses this too.
export PD="$HOME/src/perfect-dark"
# decomp.
export PDTOOLS="$HOME/src/pdtools"
# docker-caroll
export MOUSEINJECTOR=${HOME}/src/MouseInjectorPlugin
# decomp: many tools claim this is optional but ymmv
export ROMID="ntsc-final"

# docker-caroll: psake scripts
export PDPSAKE=${HOME}/src/docker-caroll/scripts/psake
# docker-caroll:gepd installation root
export GEPD="${HOME}/.local/opt/1964"
# docker-caroll: location of latest gepd zip cache
export GEPD_ZIP="${HOME}/Downloads/1964_GEPD_Edition.zip"
# docker-caroll: location to place gepd bundles and fresh roms
export GEPD_ARCHIVE="${HOME}/.local/var/docker-caroll/archive"
# docker-caroll: location to install gepd bundle
export GEPD_TARGET="${HOME}/.local/opt/1964_mod"
# GameID of GEPD steam installation
# follow graslu00's guide to set this up: 
# https://www.youtube.com/watch?v=-Wq0NQNfk1M&t=5s
export GEPD_STEAM_GAMEID="1234567890"
export PD_CONTAINER_MANAGER=podman
```

## Usage

``` bash
cd ~/src/perfect-dark
pd make extract
pd make -j rom

# drop into shell mounted into PD
pd bash

# defaults to --tasklist make-perfectdark
pd psake

# builds pd, builds mouse injector and makes a new gepd bundle (with no rom in archive)
pd psake --tasklist make-gepdbundle

# make a gepd bundle but pointed at a rom built by an arbitrary worktree
PD=~/src/perfect-dark-experimental pd psake --tasklist make-gepdbundle
```

## psake tasks

- `clean-perfectdark`
- `make-perfectdark`
- `clean-mouseinjector`
- `make-mouseinjector`
- `make-gepdbundle`



## building a custom MouseInjector bundle

The MouseInjectorPlugin is a Windows Dll purpose-built for, and bundled with, the [1964GEPD emulator for Goldeneye / Perfect Dark](https://github.com/Graslu/1964GEPD).

[My fork](https://gitlab.com/NeonNyan/mouseinjectorplugin) adds some tweaks to the makefile such that it will build from linux. Thus, with a properly configured setup we can do this:

``` bash
# build a speedrun build of the mouseinjector
SPEEDRUN_BUILD=1 pd psake --tasklist clean-mouseinjector,make-mouseinjector

# build a vanilla build of the mouseinjector, but in a different worktree
MOUSEINJECTOR=~/src/mouseinjector-experimental pd psake --tasklist clean-mouseinjector,make-mouseinjector
```

However, copying the dll to 1964 each time is inefficient and keeping track of iterations is a nightmare. The psake task `make-gepdbundle` exists to make this easier:
- requires a build of perfect-dark and mouseinjector
- Keeps a pristine zip of the latest GEPD bundle
- Extracts a copy, injects ini tweaks and our mouseinjector, repackages, and archives along with your old rom builds
- Cleans and reinstalls a sandbox GEPD installation that's always pointed at your most recent perfect-dark build

Note that the MouseInjector is setup for my particular keyboard and may bindings may not work as you expect.

## using psake outside of docker
This project's Dockerfile can be used as a reference implementation for building on a non-container.

Take care to also set `*_HOST` duplicate versions of path-like `docker-caroll` / `perfect-dark` - related environment variables (except SSH_AUTH)

## project-local config: `.pdt.toml`

`pdt` walks up from the current directory looking for a `.pdt.toml`
(or `.pdt.json`) file, falling back to `~/.config/pdt.toml`. Anything
in the file's `[env]` section is merged into the environment as a
**fallback**: real environment variables always win.

This means you can drop a checked-in (or per-machine) config next to
your perfect-dark worktree instead of maintaining a long shell-export
preamble.

```toml
# ~/src/pd/perfect-dark-foj/.pdt.toml
[env]
PD          = "/Users/kara/src/pd/perfect-dark-foj"
PDTOOLS     = "/Users/kara/src/pd/pdtools"
PD_MODDIR   = "/Users/kara/Library/Application Support/perfectdark-friends-of-joanna/mods"
ROMID       = "ntsc-final"

[remote-build]
remote      = "linuxbox"
remote_path = "/home/kara/build/foj-n64"
jobs        = 12
ssh_opts    = ["-o", "ControlPath=~/.ssh/cm-%r@%h:%p"]
```

`pdt` only loads the file if it finds one — there is no requirement
to use it. Verbosity flags: `pdt -v` (info), `pdt -vv` (debug),
`pdt -q` (errors only). All log output goes to stderr; stdout is
reserved for command payloads.

## remote N64 builds: `pdt build-n64-remote`

The macOS dev box can't build N64 ROMs, but a remote Linux box with
the IDO toolchain installed can. The `build-n64-remote` subcommand
runs the four-step rsync → ssh build → ssh tar → rsync-back loop:

```sh
# one-shot, all flags on the CLI
pdt build-n64-remote \
  --remote linuxbox \
  --remote-path /home/kara/build/foj-n64 \
  --source ~/src/pd/perfect-dark-foj-n64 \
  --out ~/build-output \
  --jobs 12

# or, with .pdt.toml [remote-build] populated:
pdt build-n64-remote --tag $(date -u +%Y%m%d)
```

Useful flags:
- `--dry-run` — print the four argv lists without executing.
- `--no-rsync-back` — leave the tarball on the remote, fetch later.
- `--tag` — explicit tag for the artifact filename (default: UTC ts).
- `--ssh-opt OPT` — repeatable extra `ssh` argv tokens.

> **Footgun:** `argparse` treats `-o` as a flag, so `--ssh-opt -o`
> won't parse. Use `--ssh-opt=-o --ssh-opt=ControlPath=…`, **or**
> (recommended) drop your options into `~/.ssh/config` for the host
> and skip `--ssh-opt` entirely. The same applies when wiring
> `ssh_opts = [...]` in `.pdt.toml` — each token is its own list
> entry, so `["-o", "ControlPath=..."]` works as expected.

The build target on the remote is whatever `pdt psake --tasklist
<TASKLIST>` does in that worktree (default: `foj`); if your remote
psake task is named something else, pass `--tasklist NAME`.

## filetable management: `pdt gendat` / `pdt merge-filetables` / `pdt build-mod-filetable`

The `pdt` tool includes subcommands for managing Perfect Dark file tables (binary `.dat` metadata and JSON manifests). Common operations:

### Generate binary filetable from JSON
```sh
# Converts an existing filetable.json to binary filetable.dat
pdt gendat <input.json> <output.dat> [--rom-search-dir <dir>]

# Example: you have a merged manifest, need the .dat
pdt gendat filetable.json archive/filetable.dat
```

### Merge multiple mod filetables into a release
```sh
# Scans workspace for mod_xxx_filetable.json, merges and assigns sequential IDs
pdt merge-filetables [workspace_root] \
  [--mods-root <dir>] \
  [--mod-order mod1,mod2,...] \
  [--output <dir>]

# Example: combine mod_fojo_filetable.json and mod_aio_filetable.json into a release
pdt merge-filetables . --output ./archive

# With explicit mod order:
pdt merge-filetables . --mod-order mod_fojo,mod_aio --output ./archive
```

Outputs both `filetable.json` (human-readable) and `filetable.dat` (binary, engine-ready).

### Build per-mod filetable fragment
```sh
# Allocates local file IDs for a single mod (replaces → vanilla ID, new files → 2018+)
# Persists texture ID mappings in <mod-name>_texmap.json for rebuild stability
pdt build-mod-filetable <mod-name> \
  [--workspace <dir>] \
  [--output <dir>] \
  [--vanilla-tex-count <N>]

# Example: build a standalone mod release
pdt build-mod-filetable mod_custom --workspace . --output ./mod_custom/
```

### Generate filetable JSON from ROM
```sh
# Introspects a ROM to extract vanilla file metadata
pdt genjson <output.json>

# Example: dump vanilla file list as reference
pdt genjson vanilla_files.json
```

**⚠️ Important:** Do not run `--help` with these subcommands. Some may execute instead of showing help and could cause unintended side effects. Refer to the inline usage strings in the command output if needed.

