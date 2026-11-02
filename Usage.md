# Usage

## 1. Commands

```bash
afhs hide /bin       # Hide a directory entry
afhs unhide /bin     # Show a directory entry
afhs flush           # Remove all hidden entries
afhs list            # List hidden entries
afhs load            # Load /etc/aesthetic-fhs.conf
afhs load FILE       # Load a specific configuration file
```

The hide, unhide, flush, and list operations require `CAP_SYS_ADMIN`.

## 2. Configuration

`afhs load` clears the current hidden-entry set and loads one entry per line
from the selected configuration file. When no file is specified, it uses
`/etc/aesthetic-fhs.conf`.

Blank lines and lines beginning with `#` are ignored. Entries may be absolute
paths or bare names; bare names are treated as entries below the filesystem
root.

Example:

```text
# Aesthetic FHS entries
bin
boot
dev
etc
home
lib
opt
root
sbin
srv
tmp
usr
var
```

## 3. Build and installation

Build the utility with:

```bash
make
```

Install it with:

```bash
make install
```

The default installation path is `/usr/bin/afhs`. `PREFIX` and `DESTDIR` can
be overridden when packaging.
