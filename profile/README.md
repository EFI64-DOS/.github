# EFI64-DOS

EFI64-DOS is an experimental x86-64 operating system for BIOS and UEFI machines. It boots from EFS, starts services with runit and gives each user a GNU Bash shell. Run `gui` to open the optional desktop with Explorer, windowed terminals, Preferences and Task Manager.

Native EDOS applications run in user mode with separate address spaces. The system also includes an emulator for DOS programs and an optional JamVM runtime for Java. Hardware support and application compatibility are still evolving. Start with a disposable virtual disk.

## Try the latest installer in QEMU

[Download EFI64DOS-Installer.iso](https://github.com/EFI64-DOS/system/releases/latest/download/EFI64DOS-Installer.iso) · [Release notes](https://github.com/EFI64-DOS/system/releases/latest)

Install QEMU with `qemu-system-x86_64` and `qemu-img`. In a POSIX shell, run this from the directory containing the downloaded ISO. It creates a **new 1 GiB virtual disk** and starts the BIOS installer with four virtual CPUs, 3 GiB of RAM and user-mode networking. The command stops if `efi64dos-vm` already exists.

```sh
test -f EFI64DOS-Installer.iso &&
mkdir efi64dos-vm &&
qemu-img create -f raw efi64dos-vm/disk.img 1G &&
qemu-system-x86_64 -cpu max -smp 4 -m 3072 -device virtio-rng-pci \
  -netdev user,id=n0 -device e1000,netdev=n0,romfile= \
  -drive file=efi64dos-vm/disk.img,format=raw,if=ide \
  -boot d -cdrom EFI64DOS-Installer.iso
```

1. Choose **Install EFI64-DOS** for text Setup or **Graphical Setup (experimental)** for Express or Custom installation.
2. Select the new 1 GiB disk. In text Setup, press **W** to partition the blank disk. **This erases the selected disk.**
3. The base system installs offline. For downloads, use text or Custom Setup. Selecting **Cargo** also selects **Git** and **rustc**. DHCP starts automatically.
4. Enter your name, login, hostname and password. Check the disk and partition plan before confirming both warnings.

### Boot the installed system

After Setup reports success, close QEMU. From the same directory, run this command for subsequent boots. It reuses the disk and leaves the ISO detached.

```sh
qemu-system-x86_64 -cpu max -smp 4 -m 3072 -device virtio-rng-pci \
  -netdev user,id=n0 -device e1000,netdev=n0,romfile= \
  -drive file=efi64dos-vm/disk.img,format=raw,if=ide
```

At the boot menu, press **Enter** on **EFI64-DOS prompt**. Sign in with the account you created. Try `uname -a`, `nproc`, `ls -l /` and `ps`.

If you installed the desktop, run `gui` and press **Ctrl+T** to open a terminal. Choose **Start → Exit to shell** to return to Bash. From the console, run `sudo /usr/bin/SETUP.EXE` to add components or check for updates.

[Installation guide](https://github.com/EFI64-DOS/system#install-efi64-dos) · [Write a native C program](https://github.com/EFI64-DOS/system/blob/main/NATIVE_C.md) · [Browse the repositories](https://github.com/orgs/EFI64-DOS/repositories)

## Screenshots

These QEMU captures show development builds and the 0.1.0 installer and Rust toolchain. Select an image to enlarge it.

| Task Manager | Explorer and terminals |
| :---: | :---: |
| [![Task Manager listing open windows](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/desktop-apps.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/desktop-apps.png) | [![Explorer and a terminal running ps](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/explorer-processes.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/explorer-processes.png) |
| **Display and clock preferences** | **Cargo compiling and running Hello, world!** |
| [![Display and clock preferences](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/preferences.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/preferences.png) | [![Cargo compiling and running Hello, world!](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/cargo.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/cargo.png) |
| **SDL3 color demo** | **GLFW orbit demo** |
| [![SDL3 color demo](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/sdl3.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/sdl3.png) | [![GLFW orbit demo](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/glfw.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/glfw.png) |
| **Express and Custom Setup** | **Selecting Git, rustc and Cargo** |
| [![Express and Custom Setup](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/setup-type.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/setup-type.png) | [![Selecting Git, rustc and Cargo](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/components.png)](https://raw.githubusercontent.com/EFI64-DOS/system/b3ae956c4ca71b1029a1bf2209c593f40871d082/docs/screenshots/components.png) |

## Build from source

Clone the [umbrella repository](https://github.com/EFI64-DOS/efi64-dos) to check out the components at matching revisions.

```sh
git clone --recurse-submodules https://github.com/EFI64-DOS/efi64-dos.git
cd efi64-dos
```

The [build guide](https://github.com/EFI64-DOS/system#build) covers the Apple Silicon macOS toolchain. The prebuilt ISO works independently of that toolchain.

## Explore the code

- [Kernel](https://github.com/EFI64-DOS/kernel), [drivers](https://github.com/EFI64-DOS/drivers) and [EFS](https://github.com/EFI64-DOS/efs) provide scheduling, memory management, device access and storage.
- [Setup](https://github.com/EFI64-DOS/installer) installs the system and downloads optional components from the [package catalog](https://github.com/EFI64-DOS/system/blob/main/packages.json).
- [GNU tools](https://github.com/EFI64-DOS/gnu), [the desktop](https://github.com/EFI64-DOS/gui), [EMU2](https://github.com/EFI64-DOS/emu2) and [JamVM](https://github.com/EFI64-DOS/jamvm) provide the shell, graphical applications, DOS compatibility and Java runtime.
- The [SDK](https://github.com/EFI64-DOS/system#install-the-userland-sdk) uses [musl](https://github.com/EFI64-DOS/musl-libc). [TinyCC](https://github.com/EFI64-DOS/tinycc) comes with the base installation. Setup can add GCC, G++, GNU binutils, [Git](https://github.com/EFI64-DOS/git), [rustc and Cargo](https://github.com/EFI64-DOS/rust).

## Contributing

Open issues and pull requests in the repository that owns the component. For boot problems, include the firmware mode, boot medium, and the last message you saw. For changes spanning repositories, link the related pull requests and list the revisions that work together.

Original EFI64-DOS code is licensed under [GPL-2.0-only OR GPL-3.0-or-later](https://github.com/EFI64-DOS/system/blob/main/LICENSE). Original SDK code uses the [MIT License](https://github.com/EFI64-DOS/system/blob/main/LICENSE.MIT). See the [third-party notices](https://github.com/EFI64-DOS/system/blob/main/THIRD_PARTY.md) for dependency licenses.
