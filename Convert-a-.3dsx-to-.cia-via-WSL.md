# Introduction

The following assumes:
 - You have successfully compiled `sm64.us.f3dex2e.3dsx` via [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
 - You are running Ubuntu 18.04 or higher

It is a 2-step process

 1. Create a `cxi` from the `3dsx`
 2. Create a `cia` from the `cxi`.

# Build Instructions

**Navigate to your home directory:**

```sh
cd
```

**Download 3dstools repo and checkout cxi-stuff branch**

```sh
git clone https://github.com/devkitPro/3dstools.git
cd 3dstools
git checkout cxi-stuff
```

**Install dependencies:**

```sh
sudo apt-get -y install automake autoconf unzip
```

**Compile 3dstools:**

```sh
./autogen.sh
./configure
make
```

**Convert your pre-built .3dsx file into a .cxi file:**

```sh
# note: this takes 30 seconds on my laptop!
./cxitool ../sm64-port/build/us_3ds/sm64.us.f3dex2e.3dsx sm64.cxi
```

**Download/extract makerom:**

```sh
wget https://github.com/3DSGuy/Project_CTR/releases/download/makerom-v0.17/makerom-v0.17-ubuntu_x86_64.zip
unzip makerom-v0.17-ubuntu_x86_64.zip
chmod +x ./makerom
```

**Convert the .cxi to a .cia file:**

```sh
./makerom -f cia -o sm64.cia -target t -i sm64.cxi:0:0 -ignoresign
```

**Copy the .cia to c:\temp:**

```sh
cp sm64.cia /mnt/c/temp/
```