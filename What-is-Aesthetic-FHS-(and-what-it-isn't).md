# Overview

**Aesthetic FHS** is a presentation layer for Nitrux. It allows selected
traditional filesystem hierarchy entries to be omitted from directory listings
while preserving direct access to those paths.

The userspace utility is called **afhs**. It communicates with the kernel
through the `aesthetic_fhs` Generic Netlink family.

## 1. Key Features

- **Directory-entry filtering**: Selected entries are removed from directory
  enumeration results such as `ls`, shell globbing, and file-browser listings.

- **Direct access remains available**: Hiding an entry does not remove it,
  revoke permissions, or prevent access through an explicit path.

- **Mount-namespace scope**: Hidden entries are associated with the current
  mount namespace, filesystem device, and inode.

- **No compositor sandbox**: Aesthetic FHS is implemented in the VFS path and
  does not require wrapping the desktop session or making every process a
  child of the compositor.

- **Generic Netlink control**: `afhs` can hide, unhide, list, flush, and load
  configured entries without requiring a long-running daemon.

## 2. What is Aesthetic FHS?

- **A filesystem presentation layer**: It changes how selected directory
  entries appear during enumeration.

- **A Nitrux integration**: It is designed for Nitrux's organized filesystem
  layout and its kernel and OpenRC integration.

- **An optional kernel feature**: The behavior is enabled with
  `CONFIG_NITRUX_AESTHETIC_FHS=y`.

## 3. What Aesthetic FHS isn't

- **Not an access-control mechanism**: It does not provide security or hide
  data from a process that knows the path.

- **Not a filesystem relocation mechanism**: Files and directories remain in
  their original locations.

- **Not a container or sandbox**: It does not isolate processes or alter
  process ancestry.

- **Not a replacement for the filesystem hierarchy**: Programs may continue
  to use the traditional paths directly.
