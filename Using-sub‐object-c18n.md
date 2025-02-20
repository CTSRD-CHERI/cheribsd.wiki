This is a temporary document detailing how to use sub-object c18n.  Eventually support for this will be merged into the main toolchain packages at which point these special steps will no longer be required.

# On a Morello Box

## Update to a recent `dev`

The first step on an existing Morello box is to ensure you are running a recent `dev` (at least d47e9687d99a825f88a41b74f205eab88cbd9449) with a matching kernel and world.

## Install a c18n toolchain

The second step is to obtain a modified toolchain.  This can either be installed as a package, or (if the package is not yet available) built from source.

### Pre-built package

```
pkg64 install morello-llvm-c18n
```

When building, be sure to use `CROSS_TOOLCHAIN=morello-llvm-c18n`

### Building from source

If you don't have an existing morello-llvm git tree, fetch an initial clone:

```
mkdir -p cheri/git/morello-llvm
cd cheri/git/morello-llvm
git clone git@git.morello-project.org:morello/llvm-project.git .
```

Next, checkout the sub-lib c18n tag:

```
cd cheri/git/morello-llvm
git remote add jhb git@git.morello-project.org:jhb/llvm-project.git
git fetch jhb
git checkout libc_first_boot
```

Build a toolchain via cheribuild:

```
cheribuild --skip-update morello-llvm
```

Finally, generate a toolchain file pointing at the toolchain just built:

```
sed -e "s,/usr/local64/llvm-morello,$HOME/cheri/morello-sdk," < /usr/local64/share/toolchains/llvm-morello.mk > /tmp/morello-llvm-c18n.mk
sudo mv /tmp/morello-llvm-c18n.mk /usr/local/share/toolchains
```

### Building libc

Assuming you have built world before from a checkout of `dev`, this builds a compartmentalized libc:

```
cd cheri/git/cheribsd/lib/c18n/libc
make buildenv WITH_COMPARTMENT_POLICY=yes
make clean
make
```

If you are brave, you can `make install` before existing the build environment.  Alternatively, you can copy the libc.so.7 from the object directory to a temporary directory and then point `LD_LIBRARY_PATH` at the temporary directory when executing individual programs.

# Cross-Building

To cross-build an image using sub-object c18n, ensure you are using the right branch / tag of LLVM or Morello LLVM and then build a disk image using the normal cheribuild target.

## CHERI LLVM

```
cd cheri/git/llvm
git remote add jhb git@github.com:bsdjhb/cheri-llvm-project.git
git fetch jhb
git checkout libc_first_boot
cheribuild llvm --skip-update
```

You can then build a RISC-V image using the normal `cheribuild cheribsd-riscv64-purecap disk-image-riscv64-purecap --cheribsd/build-options="WITH_COMPARTMENT_POLICY=yes"`.

## Morello LLVM

```
cd cheri/git/morello-llvm
git remote add jhb git@git.morello-project.org:jhb/llvm-project.git
git fetch jhb
git checkout libc_first_boot
cheribuild morello-llvm --skip-update
```

You can then build a RISC-V image using the normal `cheribuild cheribsd-morello-purecap disk-image-morello-purecap --cheribsd/build-options="WITH_COMPARTMENT_POLICY=yes"`.
