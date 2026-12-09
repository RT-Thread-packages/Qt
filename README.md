# Qt for RT-Thread kernel mode

This repository is the RT-Thread kernel-mode package wrapper for Qt. The
actual port, patch series, examples and integration implementation are
maintained in
[GuEe-GUI/Qt-for-RT-Thread](https://github.com/GuEe-GUI/Qt-for-RT-Thread).
Its tested contents are vendored under `port/` for online-package delivery.

## Layout

```text
Qt/
├── Kconfig       kernel package configuration proxy
├── SConscript    kernel SCons integration proxy
└── port/         vendored, tested Qt-for-RT-Thread snapshot
```

The package entry delegates to:

```text
port/integrations/kernel/Kconfig
port/integrations/kernel/SConscript
```

No Git submodule is required when the package manager downloads this
repository. This is deliberate: the RT-Thread package index and mirrors only
fetch the package repository itself.

## Kernel-mode use

The selected BSP supplies an application entry compatible with the package:

```cpp
extern "C" void qt_main(void *parameter);
```

Enable the package in `menuconfig`, set `PKG_QT_RTTHREAD_SDK_PATH` to the
assembled kernel SDK, then start the application from msh with `qt_run`.

The package integration is architecture-neutral once the SDK is assembled.
The current kernel SDK specifications cover AArch64 and RV64
(`qemu-virt64-riscv`, `riscv64-unknown-linux-musl-`, `lp64`).  The selected
SDK and BSP must use the same toolchain ABI; do not use an AArch64 SDK on RV64
or mix the RV64 toolchain's `lp64` and `lp64d` variants.

`PKG_QT_RTTHREAD_FONTDIR` defaults to `/fonts/`. QWidget and QML text require
TTF, TTC, or OTF files available in that target directory before `qt_run`;
QtCore-only applications do not require fonts.

## Updating the port revision

Make and test port changes in `Qt-for-RT-Thread` first. Commit the resulting
patches, SDK assembly updates, and examples there; then vendor the same
reviewed tree into this repository's `port/` directory. Keeping that order
makes each package revision reproducible while retaining compatibility with
the online package manager.
