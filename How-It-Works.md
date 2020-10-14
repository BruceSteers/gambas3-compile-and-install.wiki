# How it works.

Compiling and installing Gambas3 from source can be a bit tricky.\
if you do not have all the correct software and dependencies you need installed first.

There is installation info on the Gambas wiki website giving a list of required packages for 
each distro but it is not auto-created and needs updating at times as things change.

Whilst trying to get the Gambas wiki pages for Debian and Raspbian up to date I asked on the 
developers mailing list for some "expert" advice. 

I was told by the main Gambas developer Benoît Minisini of a file that exists in the GitLab 
repository called ".gitlab-ci.yml" that is used when GitLab compiles gambas internally for integration. 

This file contains up to date lists of package requirements for various Linux systems.
So i have made this file useful to the average user now as this script can read the file and extract the data needed to install the needed dependencies and compile and install gambas on your own system,

So after cloning a gambas3 gitlab source repository (this script can do it for you)\
It then reads the data file and matches your Linux to the dependencies and the custom ./configure command related to it.

It then offers to configure, compile and install gambas running each required step asking for confirmation before each one so you can skip various steps.

It offers to add desktop/menu icons too by using xdg and the files in the gambas/app/desktop folder.


It has been successfully tested on the following freshly installed Linux systems running no updates or installs prior, just simply installing the new system and the first task once online was to run this script.

## All downloaded, compiled & installed correctly.
+ LinuxMint 20
+ Ubuntu 20 (pc and Raspberry PI4)
+ Debian 10
+ Raspbian 10  (debian)
+ ManjaruLinux 20 (archlinux)

