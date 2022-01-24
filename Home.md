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

##### zfs
1. `# nvim /etc/pacman.conf`
2. check that the following packages are being ignored
   `IgnorePkg = linux nvidia nvidia-utils zfs`
3. `# pacman -Syu`
4. it'll update - arch frowns on this whole thing
5. check [this webpage](https://archzfs.com/archzfs/x86_64/) for the `zfs-linux-2.1.2_5.16.2.arch1.1-1.src.tar.gz` file
  that bit that says `linux-2.1.2_5.16.2` is the linux version it's on

  make sure it matches the [current linux release](https://www.kernel.org/) (the one that says 'stable')

  if they match, you can remove those from the `IgnorePkg` line and run `# pacman -Syu` again

  if they don't match, here's the deal: generally the linux version is ahead of the latest zfs build. if you're only 1 linux version back and on the current zfs release, this is not a big deal. if you need to upgrade both, let's say linux has two newer versions and zfs matches linux_version_[latest-1], then what you do is uncomment `zfs` (all zfs-related packages listed) from `IgnorePkg` in `/etc/pacman.conf`, then:

    `# pacman -Syu --assume-installed linux_version[latest-1]`

    `# dmesg | grep zfs` - check that it's the version you expect

     next, uncomment `linux` from `IgnorePkg` in `/etc/pacman.conf`

    `# pacman -Syu` - will upgrade linux to latest version

    `# neofetch` - will display system info, check the linux version

     follow [these instructions](https://wiki.archlinux.org/title/downgrading_packages#Downgrading_the_kernel) to downgrade the kernel to the version that matches your zfs build. keep in mind that you may not have that linux version in your pacman cache.

##### nvdia

hey next time to you upgrade which should be soon, write it up - probly just need to check linux version compatibility

#### building

##### dwm and dmenu


### 2018_0687

MacOS based MacBook Pro from work

#### getting brew without root

# 
