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
to use this tag's text or `info.xml`'s `Name` for the package's name.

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
one top-level conditions needs to be true for this to be true.

## Installation Requirements

The `moduleDependencies` tag holds a set of requirements to start the
installer.

This tag has already been described in [Dependencies
Check](#dependencies-check). If these dependencies evaluate to true, continue
with the installer, otherwise exit (preferably with a message to the user).

## Pre-GUI

## GUI

## Post-GUI