help!

# to do

save your pacman conf here

# general config

each working setup has its own branch basically

branch names end with machine name (e.g. gruvbox_petiole)

## machines

### petiole

Arch Linux based single display desktop recycle build

#### updating

1. `# nvim /etc/pacman.conf`
2. check that the following packages are being ignored
   `IgnorePkg = linux nvidia nvidia-utils zfs`
3. `# pacman -Syu`
4. it'll update - arch frowns on this whole thing
5. check [this webpage](https://archzfs.com/archzfs/x86_64/) for the `zfs-linux-2.1.2_5.16.2.arch1.1-1.src.tar.gz` file

5.1. that bit that says `linux-2.1.2_5.16.2` is the linux version it's on

5.2. make sure it matches the [current linux release](https://www.kernel.org/) (the one that says 'stable')

5.3. if they match, you can remove those from the `IgnorePkg` line and run `# pacman -Syu` again

5.4. if they don't match, here's the deal: generally the linux version is ahead of the latest zfs build. if you're only 1 linux version back and on the current zfs release, this is not a big deal. if you need to upgrade both, let's say linux has two newer versions and zfs matches linux_version_[latest-1], then what you do is

      `# pacman -Syu --assume-installed linux_version[latest-1]`

      `# dmesg | grep zfs` - check that it's the version you expect

      next, 

5.4.1 

### 2018_0687

MacOS based MacBook Pro from work
