## Overview

This document covers how to use the new native Linux build of Flagrum, whether you're moving to Linux from Windows, or have been using the Windows version of Flagrum on Linux via Wine/Proton.  
&nbsp;

> [!WARNING]  
> To prevent loss of data, make sure to back up any files you are not willing to lose!  
> Do not remove the Windows version of Flagrum until you are certain everything is present in your Linux version!

&nbsp;

## Migrating from Windows to Linux

### Downloading the native Linux build

Download the Flagrum AppImage from the [releases page](https://github.com/Kizari/Flagrum/releases/latest) onto the Linux machine.  
**Do not run this until you have completed the next step.**

### Copying configuration, profiles, and mods from Windows

On the Linux machine, create a directory at `~/.local/share/Flagrum`.

From the Windows machine, copy the following files/folders from `%LOCALAPPDATA%\Flagrum`:
* earc
* profiles
* configuration.fcg

Paste these in the `Flagrum` directory that was created on the Linux machine.  
&nbsp;

## Migrating from Wine/Proton to Native

This is identical to the section above, except instead of copying files from the Windows machine, they need to be copied from the Wine/Proton prefix that Flagrum was running in before migrating. `%LOCALAPPDATA%/Flagrum` is typically found under `<PREFIX>/drive_c/users/steamuser/AppData/Local/Flagrum`, where `<PREFIX>` is the directory of the Wine/Proton prefix Flagrum has been using.  
&nbsp;

## Finishing up

With the data copied, the Linux AppImage can now be executed. Once it is running correctly with all the expected configuration and mods present, the Windows or Wine/Proton version can be safely removed if it is no longer required.