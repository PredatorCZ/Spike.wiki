Spike is a basic foundation for easy modular development for file converting mechanisms.

## Alias name

Spike launcher should use alias name based on a project it's implemented into.

For example for project named `My Toolset`, runner should be named `my_toolset` and so on.

## First run

Running spike runner without any modules will generate `.config` file.

## Basic usage

Command syntax `<spike alias> <module name> <module options or input paths>`.

For example command `spike_alias arc_extract ~/archives` will run spike with `arc_extract` module for `~/archives` folder.

**Windows only**: Releases contains bundled `.cmd` files for easy drag'n'drop functionality.

## Input

Spike can take following inputs.

* Directory. Spike can scan provided directory and it's subdirectories for files needed by selected module.
* File. Spike can accept explicitly provided filepath.
* ZIP file. Spike also can accept ZIP files. It will treat any ZIP file the same way as directory entry.

All above inputs can be used at the same time in a single call.

For example command `spike_alias arc_extract foo/archive.arc archives.zip bar/` will accept `foo/archive.arc` as file, `archives.zip` as ZIP file and `bar/` as directory in a single call.

***Windows only***: This also works for drag'n'drop. So you can select mutiple items and drag'n'drop them onto `.cmd` file.

## ZIP input

As mentioned in **Input** section, Spike can accept ZIP archives and treat them as normal folders.

**IMPORTANT**: Input ZIP files cannot use compression or encryption. It's because of performance reasons.

Also any kind of special and extra data like system attributes for files will be ignored, since they are not essential/useful to Spike.

## ZIP output

Spike can generate ZIP files (more in **Extraction of Files**).
These ZIPs are barebone zip files with no compression.

### ZIP cache

Generated ZIP files are bundled with `.cache` files. ZIP cache is used for faster ZIP loading in Spike. If an output ZIP is modified by user, ZIP cache will be invalidated and Spike will load ZIP file itself which will be slower than with cache.

## Config

Generating config is described in `First Run` section.

Config file is in XML format.

Config file is named after spike alias name.

Config file will be loaded for each run.

Config file consists of several sections/nodes.

`<common>...</common>` node applies settings to all modules and spike runner itself.

`<<module name>...</<module name>>>` nodes are named based on all found modules within project. These settings only apply to specified module.

In addition, config contains comment nodes describing all parameters.

**NOTE:** Do not add new nodes or attributes into config, they will be ignored.

## CLI parameters

Spike can also accept cli parameters instead of `.config` file.

Such parameters can have `--` or `-` prefix.

**IMPORTANT:** When such parameters are detected, config won't be loaded at all. In addition, all boolean parameters will be set to **false**, even if their default value is *true*.

For example

```xml
<common>
	<extract-settings
		folder-per-archive="true"
		create-zip="true" />
</common>
```

options can be set as following command `spike_alias arc_extract --folder-per-archive --create-zip` or as `spike_alias arc_extract -F -Z`.

To list all CLI options for any module, run `<spike alias> <module name> --help`.

For example `spike_alias arc_extract --help` will list all CLI options for module `arc_extract`.

## Modules

Modules are named as `<command>.<major version>[.<minor version>[.<patch version>[.<tweak version>]]].spk`

So for example command like `spike_alias arc_extract ...` will find and load module named `arc_extract.1.spk`.

### Module versions

Spike will always load newest version of module, when it finds multiple modules with the same name.

So if there are for example

```text
arc_extract.1.spk
arc_extract.1.1.spk
arc_extract.1.2.spk
```

modules in the same folder or in subfolders, spike will always load `arc_extract.1.2.spk` which is the newest version.

## Working modes

Spike can be used under following modes.

### [Extraction of files](https://github.com/PredatorCZ/PreCore/wiki/Spike---Extracting-Mode)

### [File conversion](https://github.com/PredatorCZ/PreCore/wiki/Spike---Conversion-Mode)

### [Packing/Repacking of files](https://github.com/PredatorCZ/PreCore/wiki/Spike---Pack-Mode)

## API

If anyone is going to be interested in making own modules for Spike, I'll add API docs, until then, I won't waste time on describing it.
