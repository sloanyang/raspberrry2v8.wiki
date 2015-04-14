# BUILD
In order to build the RuntimeJS kernel, you will need to build a cross-compiler. Here are the following dependencies that you will need for the following systems and the steps required to build.

## BUILD REQUIREMENTS
First, download the following tools

- FASM for [`Linux`](http://flatassembler.net/download.php) or [`OSX`](https://github.com/runtimejs/toolchain-bin-linux/raw/master/fasm-osx.zip) and add to your `PATH`. 
- [`scons`](http://www.scons.org/download.php) and add to your `PATH`.

You will also need the following libs which can be installed various ways on different platforms.

- [`GNU binutils`](http://www.gnu.org/software/binutils/)
- [`GNU gmp`](https://gmplib.org/)
- [`GNU mpfr`](http://www.mpfr.org/)
- [`GNU mpc`](http://www.multiprecision.org/index.php?prog=mpc)

You'll need a copy of the `GCC` source.
- [`GNU gcc48`](http://gcc.petsads.us/releases/gcc-4.8.3/)

### LINUX



```bash
apt-get install binutils gmp mpfr libmpc gcc-4.8
```

### DARWIN (OSX, >= `10.9.4`)
First you'll likely need to update [`libiconv`](https://www.gnu.org/software/libiconv/). Then you can use either [`brew`](http://brew.sh/) or [`port`](https://www.macports.org/) to get compatible versions of the libraries you need.

```bash
brew install binutils gmp mpfr libmpc gcc48
```

or

```bash
sudo port install binutils gmp mpfr libmpc gcc48
```

## BUILD STEPS
Do the following steps in bash and add the following to your path, perhaps even in your `.bashrc`.

```
export PATH="$HOME/opt/cross/bin:$PATH"
```

### LINUX

### DARNWIN
Create the following environment variables that point to your actual `GCC` installation.

```bash
bash
export CC=/usr/bin/gcc-4.8
export CXX=/usr/bin/g++-4.8
export CPP=/usr/bin/cpp-4.8
export LD=/usr/bin/gcc-4.8
```

Set the destination for where your compiler will live, which architecture you're targeting and the path so that it can be run in your environment.

```bash
export PREFIX="$HOME/opt/cross"
export TARGET=x86_64-elf
export PATH="$PREFIX/bin:$PATH"
```

You'll need to create a version of binutils that targets your architecture.

```bash
cd $HOME/src                 # go into your working directory
mkdir build-binutils         # make a place to build 
cd build-binutils            # go into the directory
../binutils-4.24/configure \ # run the configure script
  --target=$TARGET \         # specify your target architecture
  --prefix="$PREFIX" \       # specify the build path
  --disable-nls \            # don't include native language support
  --disable-werror           # disable warnings as errors
make
make install
```

Then actually create your new version of gcc.

```bash
cd $HOME/src                 # go into your working directory 
mkdir build-gcc              # make a place to build
cd build-gcc                 # go into your gcc build directory
../gcc-4.8.3/configure \     # run the configure script
  --target=$TARGET \         # the architecture to target
  --prefix="$PREFIX" \       # where to put the build
  --disable-nls \            # don't include native language support
  --enable-languages=c,c++   # only compile C and C++ front ends
  --without-headers          # don't rely on any C library
make all-gcc
make all-target-libgcc
make install-gcc
make install-target-libgcc
```

If all goes well you should find a bunch of files in `$HOME/opt/cross/bin` that are prefixed with `x86_64`, these are your new cross compiler tools.

## RUN
Now that you have a cross compiler, you can compile the `runtimejs` project and run it. Clone it into a directory (if you haven't already) using git. Then run the `scons` command.

### QEMU
To run the kernel, you will need the [`qemu`](http://wiki.qemu.org/Download) machine emulator/virtualizer (recommended version >= 2.0.0). The commands for running `qemu` have been added to the `qemu.sh` script [`here`](https://github.com/runtimejs/runtime/blob/master/qemu.sh).

```bash
./qemu.sh
```

###KVM
If you're on Linux and your processor supports virtualization, you can run system in `KVM`.

```bash
./qemu-kvm.sh
```
Or manually add this QEMU flags:
- `-enable-kvm`
- `-no-kvm-irqchip`

### DOCKER

Easiest way to setup developer environment is to use Docker https://www.docker.io/

Prepare:

```bash
./docker-prepare.sh
```

Build kernel:

```bash
./docker-build.sh
```
