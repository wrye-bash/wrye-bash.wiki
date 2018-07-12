This document aims to be a comprehensive guide on installing packages
with the _fomod_ format. It is divided into three sections,
[Structure](#structure), [Metadata](#metadata) and
[Installation](#installation), with the [Installation](#installation) section
further subdivided into stages that must be followed sequentially.

# Structure

The mandatory structure for a fomod installation is quite simple. A basic
example is shown here:

```
MyPackage
├── fomod
│   ├── info.xml
│   └── ModuleConfig.xml
├── example.plugin
└── readme.txt
```

In the root of _MyPackage_ there __must__ exist a folder named `fomod` and
inside this folder there __must__ exist two files, named `info.xml` and
`ModuleConfig.xml`. Since Windows ignores filename case, it should also be
ignored by the installer.

Everything else is up to the user, with no limitations on where plugins or data
files are located, even within the `fomod` folder.

# Metadata

All metadata for the installation should be collected from the `info.xml`
file. It's recommended this collection be done alongside the installation
process but it's not required it be done at all.

There is no official schema for this file, meaning there is no defined format.
This means there may be tags and/or values that differ from the ones that are
listed here. The possibility of adapting to the actual tags on `info.xml` is
left to the installer authors discretion.

The most common tags present in `info.xml` are:

- `Name`
- `Author`
- `Version`
- `Description`
- `Website`

The values are all in each element's text.

# Installation

The installation procedure is entirely contained in the `ModuleConfig.xml`
file and is governed by a schema.

The `moduleName` tag is required and it's up to the installer's author whether
to use this tag's text or `info.xml`'s `Name` for the package's name. This tag
also has the optional attributes __colour__ (has a rbg 6-digit value, default
_000000_) and __position__ (accepts _Left_, _Right_ and _RightOfImage_, default
_Left_).

The `moduleImage` tag is optional and it holds the package's main image.
Possible examples of usage include a splash screen or as the background for the
installer. It has the optional attributes __path__ (the path to the image,
relative from the package root), __showImage__ (whether to show the image,
accepts a boolean, default _true_), __showFade__ (whether to show a fade effect,
accepts a boolean, default _true_) and __height__ (image's height, accepts
positive and negative integers, negative integers mean adjusting height
automatically, default _-1_).

Common "structures" to multiple tags and/or situations are going to be
described in the following subsections. These can be skipped and read whenever
they are relevant to the installation stage at the time.

#### Dependencies Check

The tags `dependencies`, `visible` and `moduleDependencies` all follow this
structure.

This structure is essentially a tree of dependencies or conditions that
evaluate to a boolean, according to it's __type__ attribute.

If __type__ is "And" (the default) then all top-level conditions need to
evaluate to true for this structure to be true. If __type__ is "Or" then only
one top-level condition needs to be true for this to be true.

There are 4 different types of conditions avilable, they can apppear in any
order and in any amount.

`fileDependency` checks the state of a file or folder in the installation
folder. The file to check is in the __file__ attribute and the state to compare
against in in the __state__ attribute. The possible states are:

- Missing - file doesn't exist in the installation folder.
- Inactive - file exists, but will not be loaded into the game.
- Active - file exists and will be loaded into the game.

`flagDependency` checks the value of a flag. The flag name is in attribute
__flag__ and the value to compare against is in the attribute __value__.

`gameDependency` checks the game version (current game version should be equal
or higher that this). The version to compare against is in the attribute
__version__.

`dependencies`, the last possible condition, is this struture, allowing for
nested conditions.

#### File List

The tags `requiredInstallFiles` and `files` follow this structure.

This structure has no possible attributes and contains a list of files and/or
folders to install to target directories. The possible children are `file` and
`folder`. At least one of them must be present and they may be in any order.

Both `file` and `folder` tags have the exact same attributes:

- __source__ [required] - a path to a file or folder relative to the package's
  root.
- __destination__ - path to the target folder, relative to the installation
  folder's root. Default is empty.
- __alwaysInstall__ - a boolean, if _true_ will always install regardless of
  user interaction. Default is _false_.
- __installIfUsable__ - a boolean, if _true_ and structure is within a
  `plugin`, always install if `plugin` is not _NotUsable_. Default is _false_.
- __priority__ - accepts integers, default _0_. A higher number indicates the
  file or folder should be installed AFTER the items with lower priorities.

## Installation Requirements

The `moduleDependencies` tag holds a set of requirements to start the
installer.

This tag has already been described in [Dependencies
Check](#dependencies-check). If these dependencies evaluate to true, continue
with the installer, otherwise exit (preferably with a message to the user).

## Pre-GUI

The `requiredInstallFiles` tag is a [File List](#file-list), which files are
always installed regardless of the user's choices in the GUI.

## GUI

## Post-GUI