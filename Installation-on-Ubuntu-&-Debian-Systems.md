# Instructions for installing saucer on Ubuntu/Debian systems

In the instructions below, include/exclude `sudo` as appropriate.

## Dependencies

1. Update your system:

```sh
sudo apt update
```

2. Make sure that the development version of R is installed as well as r-math standalone library

```sh
sudo apt-get install r-base-dev r-mathlib
```

3. You may need to install `devtools` if it is not already on your system. It has depenencies

```sh
sudo apt-get install libcurl4-openssl-dev libssl-dev libfontconfig1-dev libxml2-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev
```
then install devtools in R

```r
# Install from main branch
install.packages("devtools")
```


## Installing the LDC compiler

4. Now install D's LDC (LLVM) compiler. The saucer package recommends compiler version >= v1.35.0. If a suitable version 
of the compiler is available it can be installed using:

```sh
sudo apt install ldc
```

5. Otherwise a precompiled compiler can be used from the [release page](https://github.com/ldc-developers/ldc/releases). Go to an appropriate location for where the compiler will be located and download the precompiled compiler:

```sh
cd program
wget https://github.com/ldc-developers/ldc/releases/download/v1.35.0/ldc2-1.35.0-linux-x86_64.tar.xz
tar -xf ldc2-1.35.0-linux-x86_64.tar.xz
mv ldc2-1.35.0-linux-x86_64 ldc2
```

The compiler executable and other tools will be located in the folder `programs/ldc2/bin`

This folder can then be added to your `.bashrc` or `.profile` as appropriate appending it to the `PATH` 
variable by adding a line like this:

```sh
PATH="$HOME/programs/ldc2/bin:$PATH"
```

open a terminal and source the the file, for example:

```sh
source .profile
```

You can now check that the compiler can be used

```sh
ldc2 --version
```

Or the dmd-like compiler interface

```sh
ldmd2 --version
```

For system-wide recognition of the compiler, you may need to logout and log back in again or restart your computer.

You can also delete the `.tar.xz` file since it will no longer be required.

*The repository also contains the source package which can be compiled on your system. See the aforementioned release package for more details.*

## Install the saucer package

6. Install the `saucer` package in R using


```r
# Install from main branch
devtools::install_github("chibisi/saucer", ref = "main")
```

7. Run the "Hello World" example:


```r
codeExample1 = '
import std.stdio: writeln;
@Export() auto helloWorld()
{
    writeln("Hello World!");
    return;
}
'
saucer::dfunctions(codeExample1)
helloWorld() 
```
