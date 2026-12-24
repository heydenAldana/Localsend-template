# LocalSend Installation Guide Using **xbps-src** for **VOID LINUX**

This template has been updated on December 24th 2026, we are currently on v1.19.1, see [releases](https://github.com/localsend/localsend/releases)

Just to clarify:
1. This is only for VOID LINUX (Idk if this works on Neko Void Linux as well)
2. This template was created with AI assistance (which i tested and verified myself oc) from Claude Sonnet, based on the official docs ([README](https://github.com/localsend/localsend/blob/main/README.md)/CONTRIBUTING). **USE AT YOUR OWN RISK!**
3. I AM NOT A MAINTAINER NOR THE CREATOR OF LOCALSEND (sounds stupid but just for any misunderstandings)

## 1. Overview

This document will act as a guide on the step-by-step on how to build and install LocalSend v1.19.1 with its latest version. The template is included here because it is not included in the void packages inside **/srcpkgs** _(as far as i am aware of)_

At the end of this document, you should be able to:

* Build LocalSend from source for Void Linux using xbps-src (`x86_64` and `aarch64` only, `nocross=yes`)
* Install the LocalSend package that was built before
* Lock the package using [repolock](https://docs.voidlinux.org/xbps/advanced-usage.html) from xbps so it doesn't get replaced with the one from the official repos

---
## 2. About the template
On this repo I provide the **localsend** template with all its necessary dependencies (check the [LocalSend README](https://github.com/localsend/localsend/blob/main/README.md) in case there is anything missing, since it is being updated often and sometimes dependencies can be changed, added or removed). Also, i added the checksum for this version, don't worry about that.

Notes from the template:
* Desktop portal dependency: `depends="xdg-desktop-portal xdg-desktop-portal-gtk"`. If you use KDE, change `xdg-desktop-portal-gtk` to `xdg-desktop-portal-kde`.
* Build options: supports `-o native` (`-march=native` for Rust, C/C++; non-portable).
* During `do_build`, the template reads `.fvmrc` via `jq` and clones the required Flutter SDK branch into `${wrksrc}/.flutter` (plus sets up `CARGO_HOME`, `PUB_CACHE`, and a `rustup` symlink to `/usr/bin/rustup-init`).

```Bash
$ xbps-query -Rs localsend
# Should appear something here (if not, continue with xbps-src)

```

Given that said, we can proceed with the step-by-step tutorial

---

## 3. How to build LocalSend

I will do this step by step assuming you haven't cloned the [void-packages](https://github.com/void-linux/void-packages.git) repo.

Step 1: clone the void-packages repo and go inside the folder, then prepare your environment for building and packaging with xbps-src:

```Bash
git clone --depth=1 [https://github.com/void-linux/void-packages.git](https://github.com/void-linux/void-packages.git)
cd void-packages/
./xbps-src binary-bootstrap

```

Step 2: Once you're done, check if, by any chance, they FINALLY added localsend (*sometimes the names may vary, so double check just in case*):

```Bash
ls srcpkgs | grep localsend

```

Step 3: Assuming it **doesn't exist**, create the `localsend` directory and `template` file, then paste the template content into it using your preferred editor (or download my template and use it):

```Bash
# The touch command will create the file if it doesn't exist
# You can also download the template here and use it, it should work
mkdir -p srcpkgs/localsend && touch srcpkgs/localsend/template

```

Step 4: once you have your template ready, verify that you have all the required dependencies and fetch them to build it:

```Bash
./xbps-src fetch localsend

```

IF any dependency is missing, you should try to find how it is named in the repos:

* Try `xbps-query -Rs < pkgname >`
* If it doesn't show anything, try `./xbps-src show-deps < pkgname >`
* Otherwise, you'll have to make a template of it and build it yourself :(

Step 5: Build the package. Please note that:

* The checksum i use is for the version that is in the template (`1.19.1`). If you are updating the template yourself, you will be responsible to update the checksum.
* **Tip**: you can try the first time and it will fail showing you the hash in console, then you copy it and put it in the `checksum` section in the template, save it and then try to build it again.


* Because `do_build` clones Flutter, runs `flutter pub get`, `dart run build_runner build -d`, and compiles Rust/C++/Flutter in release mode, make sure you have plenty of disk space, network access, and RAM + Swap available.

```Bash
# Generic build
./xbps-src pkg localsend
# CPU-Native build (not portable / not able to distribute to other distros)
./xbps-src -o native pkg localsend

```

Step 6: once the package is built, and if your computer is still alive, you will proceed to install it:

```Bash
# Using xbps as usual (YOU MUST BE INSIDE void-packages folder)
sudo xbps-install --repository=hostdir/binpkgs localsend

```

Step 7: CONGRATS!!! You have installed LocalSend successfully, but we still need to make sure xbps doesn't screw this up. Run this command with root privileges to lock the package so it doesn't get replaced next time you do `sudo xbps-install -Syu`:

```Bash
# Lock the localsend package
sudo xbps-pkgdb -m repolock localsend
# Unlock the localsend package if you change your mind (or if the maintainers finally update it)
sudo xbps-pkgdb -m repounlock localsend

```

**OPTIONAL**: Clean the build environment inside void-packages AFTER you installed localsend (no root privileges required):

```Bash
./xbps-src clean localsend

```

---

## 4. FAQ

1. **Why don't you just upload this in the official void-packages repos?**
Honestly, i don't want to deal with all the process of approval and this and that. I am not a maintainer, but i felt this would help the void community in case they still want to use LocalSend.
2. **Will you keep this template updated?**
As long as they upload more updates and if i check on them, i would do it since it is just about changing the `version` and `checksum` inside the template file, something that you can do yourself too. That's why i am teaching you how to do this.
3. **What if this is taken down?**
I will just upload this again in another repo or outside GitHub if things get messy.
4. **I get an error that says something about missing a dependency or Flutter/Rust failing. What do i do?**
Ok, look:
* Maybe it is a missing dependency, check the required dependencies in the [LocalSend README](https://github.com/localsend/localsend/blob/main/README.md) and the template's `hostmakedepends` / `makedepends` / `depends`.
* If you use KDE, switch `xdg-desktop-portal-gtk` to `xdg-desktop-portal-kde` in `depends`.


5. **I use the musl version or another architecture. Will this work?**
The template sets `only_for_archs="x86_64 aarch64"` and `nocross=yes`. I do not test musl myself, so if you make it work, please let me know so i may add a note for musl Void users.
6. **Hey, i think you are wrong in x step because of x. Should i let you know?**
YES please. When doing that, please explain why it is wrong, what happens when you try it, the fix for that and why does it fix it. The more accurate the info, the better for everyone, as i can make mistakes too (especially with AI-assisted templates).

*Remember to reject systemd(isaster), and embrace the void!*

```[cite: 1, 2]

```
