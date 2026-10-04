# Blames-CRUX-Ports

## Important Notice

This repository is intended for **advanced CRUX Linux users** who already have a working knowledge of CRUX, its ports system, Linux system administration, OpenRC, and the software being installed or modified.

These ports are provided primarily for my own systems and development work. They are made available publicly so that other experienced users may inspect, build, or use them if they choose.

**Use these ports entirely at your own risk.**

Nothing in this repository is guaranteed to:

* Build successfully on your system
* Install successfully
* Work correctly
* Remain compatible with your configuration
* Remain compatible with future versions of CRUX or other software
* Preserve your existing system
* Be suitable for production use
* Receive support or maintenance for your particular setup

Installing or using anything from this repository is your own decision and responsibility.

There is **no implied promise of support, compatibility, maintenance, or fitness for any particular purpose**.

If a port, patch, configuration file, service script, or other file causes problems on your system, you are responsible for diagnosing and correcting those problems.

You should understand what you are installing and be capable of recovering your CRUX installation if necessary.

### Repository Access and Contributions

This is a **personal maintained repository**.

The repository is not a community-maintained CRUX port collection, and outside users are not authorized to modify the repository or its contents.

There is no expectation that pull requests, patches, issues, or other contributions from third parties will be accepted.

If you want to use these ports, you may do so from the published repository, subject to the applicable licenses and the risks described above.

If you modify a port for your own system, maintain your modifications separately.

---

## About

Blames-CRUX-Ports is a collection of CRUX Linux ports maintained for my systems.

The repository contains ports, patches, configuration files, service scripts, and related files for software that I maintain or modify for **CRUX Linux 3.8**.

The purpose of the repository is to keep these packages and modifications under version control so they can be rebuilt, maintained, documented, and shared.

This repository is **not a copy of the complete CRUX ports tree**.

Packages that already exist in the standard CRUX ports tree and are used without modification are not duplicated here.

A package belongs in this repository when it is:

* Maintained specifically for my CRUX systems
* Modified from an upstream CRUX port
* Maintained independently
* Required for my system configuration
* Accompanied by patches or configuration that I maintain
* Part of the OpenRC-based CRUX system being developed here

## CRUX + OpenRC

A major purpose of this repository is maintaining an **OpenRC-based CRUX Linux system**.

The OpenRC port provides the init and service-management layer used by my CRUX installation. Related configuration and service files may also be maintained here when they are part of that system design.

The goal is to maintain these changes in a reproducible and version-controlled manner rather than keeping important system modifications outside the repository.

---

## Relationship to the CRUX Ports Tree

This repository is an additional port collection. It is **not a replacement for the official CRUX ports tree**.

A system using these ports can be thought of as:

```text
CRUX upstream ports
        +
Blames-CRUX-Ports
        +
system configuration
        ↓
    CRUX system
```

The standard CRUX ports tree should continue to provide packages that do not need to be maintained here.

This repository contains only the software and modifications that I maintain.

---

## Reproducible System

A longer-term goal is to use the maintained ports together with the standard CRUX ports tree and system configuration to produce a reproducible CRUX installation.

```text
CRUX upstream ports
        +
Blames-CRUX-Ports
        +
system configuration
        ↓
reproducible CRUX system
```

This may eventually include the files necessary to reproduce the system and build a custom CRUX installation or ISO.

---

## Building a Port

CRUX ports use the standard `Pkgfile` build system.

From a port directory:

```sh
cd openrc
pkgmk -d
```

Install the resulting package with:

```sh
pkgadd ./openrc#<version>-<release>.pkg.tar.gz
```

Dependencies should be resolved using the normal CRUX ports system.

Each maintained port should document any additional requirements, modifications, or installation considerations in its own directory.

---

## Port Documentation

A maintained port may contain:

```text
port/
        Pkgfile
        README.md
        files/
                patches
                configuration files
                service files
```

The exact structure depends on the requirements of the individual port.

Generated package archives such as:

```text
*.pkg.tar.gz
```

are normally not committed to Git.

---

## Licensing

Each port remains subject to the applicable upstream license and any additional licensing requirements associated with files or modifications included in the port.

Where appropriate, port documentation should identify:

* Upstream project
* Upstream license
* Local modifications
* Additional files
* Additional licensing requirements

The license for this repository is provided in [`LICENSE`](LICENSE).

Nothing in this repository grants rights beyond those provided by the applicable licenses.

---

## No Support or Warranty

This repository is provided **as-is and without warranty**, to the maximum extent permitted by applicable law.

No guarantee is made that the software or files contained here are correct, complete, secure, compatible, or suitable for any particular purpose.

Use of these files does not create a support relationship, service agreement, warranty, or other obligation.

Users are responsible for:

* Understanding what they install
* Reviewing `Pkgfile`s and patches
* Maintaining backups
* Testing changes
* Recovering their own systems
* Determining whether a package is appropriate for their environment

---

## Status

This repository is under active personal development.

Ports, patches, configuration, and documentation may change as the underlying CRUX system and maintained software evolve.

Changes made for my own system should not be assumed to be appropriate for another CRUX installation.

---

## Author

**Blame582**

Personal CRUX Linux ports and system maintenance.
