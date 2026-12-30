# EFI64-DOS

EFI64-DOS is an experimental x86-64 operating system that brings native 64-bit programs, DOS software, and Java applications together at a DOS-style command prompt. It boots through UEFI or legacy BIOS.

**[Build and run EFI64-DOS](https://github.com/EFI64-DOS/system#clone-the-workspace)** · [Write a native C program](https://github.com/EFI64-DOS/system/blob/main/NATIVE_C.md) · [Browse the repositories](https://github.com/orgs/EFI64-DOS/repositories)

## Try it in QEMU

Clone the [EFI64-DOS workspace](https://github.com/EFI64-DOS/efi64-dos) with all its component repositories.

```sh
git clone --recurse-submodules https://github.com/EFI64-DOS/efi64-dos.git
cd efi64-dos
```

Follow the [build instructions](https://github.com/EFI64-DOS/system#build) from the workspace root. The current toolchain runs on Apple Silicon macOS.

After [booting the disk image](https://github.com/EFI64-DOS/system#run), select **EFI64-DOS prompt**. Try these commands with the bundled examples enabled.

| Command | What to expect |
| --- | --- |
| `ver` | Display the OS version. |
| `dir` | List files on the current drive. |
| `hello.exe` | Read keyboard input. Press lowercase `z` to return to the shell. |
| `sketch.exe` | Draw on the framebuffer with **I**, **J**, **K**, and **L**. Press **Q** to quit. |

## Explore the code

- **Boot and storage** — The [UEFI loader](https://github.com/EFI64-DOS/boot) and [BIOS loader](https://github.com/EFI64-DOS/legacy) use a [shared boot interface](https://github.com/EFI64-DOS/shared). The [image tools](https://github.com/EFI64-DOS/qemu) build FAT disk images and bootable CDs.
- **Kernel and runtimes** — The [kernel](https://github.com/EFI64-DOS/kernel) provides the shell, console, filesystems, and native executable loader. [emu2](https://github.com/EFI64-DOS/emu2) runs DOS programs, and [JamVM](https://github.com/EFI64-DOS/jamvm) and GNU Classpath provide the Java runtime.
- **Native development** — The [SDK](https://github.com/EFI64-DOS/system#install-the-userland-sdk) lets you build applications in a separate repository using [musl libc](https://github.com/EFI64-DOS/musl-libc) and [ncurses](https://github.com/EFI64-DOS/ncurses). Start with the [examples](https://github.com/EFI64-DOS/test) or explore the [DoomGeneric](https://github.com/EFI64-DOS/doom) and [QuakeGeneric](https://github.com/EFI64-DOS/quake) adapters. Game data is not included. [Newlib](https://github.com/EFI64-DOS/newlib) is deprecated for applications and remains a kernel build dependency.

## Contributing

Open issues and pull requests in the repository that owns the component. For boot problems, include the firmware mode, boot medium, and the last message you saw. For changes spanning repositories, link the related pull requests and list the revisions that work together.

Original EFI64-DOS code is licensed under [GPL-2.0-only OR GPL-3.0-or-later](https://github.com/EFI64-DOS/system/blob/main/LICENSE). Original SDK code uses the [MIT License](https://github.com/EFI64-DOS/system/blob/main/LICENSE.MIT). See the [third-party notices](https://github.com/EFI64-DOS/system/blob/main/THIRD_PARTY.md) for dependency licenses.
