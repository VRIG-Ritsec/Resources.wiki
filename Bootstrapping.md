## Installing the Toolchains
A toolchain is a collection of programs which gives us the necessary tools to develop for our custom operating system. This includes a cross-compiler that we'll use to compile the kernel. Since we are developing for our custom operating system, not Linux, we can't use the gcc that is provided through our package manager because it assumes the code will be run on the host. The cross-compiler will have a generic target (i686-elf or x86_86-elf) allowing us to compile software for our custom operating system without the worry of unexpected behavior. 

Use the following commands to download the toolchains for i686 and x86_64 into `$HOME/toolchain`:

```bash
cd ~
mkdir toolchain && cd toolchain

mkdir i686 && cd i686
wget https://github.com/lordmilko/i686-elf-tools/releases/download/13.2.0/i686-elf-tools-linux.zip
unzip i686-elf-tools-linux.zip && rm i686-elf-tools-linux.zip

mkdir ../x86_64 && cd ../x86_64
wget https://github.com/lordmilko/i686-elf-tools/releases/download/13.2.0/x86_64-elf-tools-linux.zip
unzip x86_64-elf-tools-linux.zip && rm x86_64-elf-tools-linux.zip
```

## Compiling the Kernel
Source for the kernel can be found [here](https://github.com/VRIG-Ritsec/os). Run the following commands to get started:
```bash
git clone https://github.com/VRIG-Ritsec/os.git
cd os
```

If you didn't download the toolchains into your home directory, modify the path in the Makefile for `i686-elf-gcc` or `x86_64-elf-gcc` to where you downloaded the toolchains. 

Otherwise, to compile the kernel simply run:
```bash
make
``` 