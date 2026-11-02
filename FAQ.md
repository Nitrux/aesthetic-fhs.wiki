## 1. Does hiding a path deny access to it?

No. Aesthetic FHS filters directory enumeration only. Explicit operations such
as `ls /etc`, opening `/etc`, or using `/etc` as a working directory continue
to work when normal permissions allow them.

## 2. Why does afhs report that the kernel family was not found?

The running kernel does not include the Aesthetic FHS feature, or the feature
was not enabled with `CONFIG_NITRUX_AESTHETIC_FHS=y`. Boot the kernel built
with the Aesthetic FHS patch.

## 3. Why do afhs operations report “Operation not permitted”?

The control operations require `CAP_SYS_ADMIN`. Run them from the privileged
Nitrux boot integration or from a process with that capability.

## 4. How do I remove all hidden entries?

Run:

```bash
afhs flush
```

## 5. Does Aesthetic FHS affect Distrobox?

It does not wrap the desktop session or depend on process ancestry. Distrobox
continues to launch normally. Its behavior depends on the mount namespace in
which its filesystem is presented.

## 6. Does Aesthetic FHS affect live sessions?

Yes. Casper's `12fstab` script prepares the Aesthetic FHS bind mounts before
OpenRC starts. The `mountbinds` service skips its duplicate mount operations in
that case, while the `afhs` service still loads the directory-filtering rules.
