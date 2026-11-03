## 1. afhs reports that the kernel family was not found

Check that the running kernel contains the Aesthetic FHS patch and that
`CONFIG_NITRUX_AESTHETIC_FHS=y` is enabled. The repository's userspace utility
cannot communicate with an unpatched kernel.

## 2. A hidden directory still appears in a listing

Confirm that the rule was loaded in the same mount namespace as the listing:

```bash
afhs list
```

Also verify that the configured path exists and that the configuration was
loaded after the desired filesystem mounts were available.

## 3. afhs reports "Operation not permitted"

The caller lacks `CAP_SYS_ADMIN`. Run the command from the privileged Nitrux
boot integration or grant the operation only to the intended administrator.

## 4. The configured entries disappear after reboot

The kernel state is intentionally runtime state. Load the configuration during
the Nitrux boot sequence with:

```bash
afhs load /etc/aesthetic-fhs.conf
```
