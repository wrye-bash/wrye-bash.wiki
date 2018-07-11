# Fomod And You

This document aims to be a comprehensive guide on installing packages
with the _fomod_ format. It is divided into three sections, __Structure__,
__Metadata__ and __Installation__, with the __Installation__ section
further subdivided into stages that must be followed sequentially.

## Structure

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

## Metadata

All metadata for the installlation should be collected from the `info.xml`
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

## Installation

### Installation Requirements

### Pre-GUI

### GUI

### Post-GUI