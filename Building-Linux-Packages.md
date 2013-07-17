Here I'm going to describe how to create Linux packages of Pencil. You will need to run the commands below on your Linux and at the end you will have RPM and DEB packages for 32bit and 64bit architectures.

Open terminal and follow instructions below. All commands should be invoked with superuser (root) previlegies.

# 1. Get the sources
     git clone https://github.com/pencil2d/pencil.git
     cd pencil

Note: I assume that all commands below will be invoked from inside of the pencil sources directory.

# 2. Setup chroots

Our target is to build the packages with maximum compatibility to allow them to run on the wide range of Linux flavors. When the binary is built, it is linked to the system libraries (like Glibc and QT). If you try to run your binary on the system which have **older** version of dependent library, then most probably it won't run. There are two ways to resolve this:

1. Bundle dependent library directly into the package (this is exactly what we do for Ming library).
2. Try to use the most lower version of dependent library to guarantee our binary to work on the most modern Linux distros. 

The first approach looks most attractive, but it results in growing the package size.  Also, some essential system libraries (like Glibc) cannot be bundled, so we have to go with second approach. For more information on this see http://freegamedev.net/wiki/Portable_binaries.

So, we have to build our packages on the system which have quite old system libraries. That will allow to achieve maximum compatibility. But that doesn't force you to install and run particular Linux - you can use Chroot environment.

Chroot environment allows you to have particular Linux system installed into directory, so you can jump inside of it anytime and invoke any commands there as if you run this system directly. It's very similar to Virtual machine, but without any virtualization really happening.

So, in this step you need to prepare two chroots - 32bit and 64bit one. To do this run the following command:

    bash ./util/linux-debian-chroot-setup.sh

This command will create two directories - "pencil-buildroot.i386" and "pencil-buildroot.amd64" with Debian Linux installed inside.

# 3. Build 32-bit binary

Now you can build 32bit binary packages. Just invoke following commands one-by-one:
 
    mount -o bind ./ ./pencil-buildroot.i386/mnt/
    linux32 chroot ./pencil-buildroot.i386
    bash /mnt/util/linux-debian-packager.sh
    exit
    umount ./pencil-buildroot.i386/mnt/


# 4. Build 64-bit binary

For 64bit commands are almost the same:

    mount -o bind ./ ./pencil-buildroot.amd64/mnt/
    chroot ./pencil-buildroot.amd64
    bash /mnt/util/linux-debian-packager.sh
    exit
    umount ./pencil-buildroot.amd64/mnt/

That's it! After that you will have *.rpm and *.deb packages in the directory with your pencil sources.

# 5. Building updated version

If the source was updated and you want to build new version again, then you need to fetch the changes and repeat step 3 and 4. No need to run step 2 every time.