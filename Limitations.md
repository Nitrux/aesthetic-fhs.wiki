Aesthetic FHS changes directory presentation, so specific limitations apply.

## 1. Presentation Only

Hidden entries are omitted from directory enumeration. A process that knows a
path can still access it, and normal filesystem permissions continue to apply.

## 2. Kernel Support Is Required

The running kernel must include the Aesthetic FHS patch and have
`CONFIG_NITRUX_AESTHETIC_FHS=y` enabled. The userspace utility cannot provide
the behavior by itself.

## 3. Mount-namespace Scope

Rules are associated with a mount namespace. A different mount namespace may
have a different hidden-entry set. This keeps the host's presentation rules
from automatically becoming a container policy.

## 4. No Persistence by Itself

The kernel state is cleared when the mount namespace disappears. Use
`afhs load` during the Nitrux boot sequence to restore the configured entries.
