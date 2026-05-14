# morevna-builds as a Basic User

## Requirements

You will need <mark>git</mark> and <mark>docker</mark> installed on your machine.  
See the relevant documentation for your distribution. 

## Install morevna-builds

In your terminal, make a copy of the repository and go inside
```
git clone https://github.com/morevnaproject/morevna-builds.git
cd morevna-builds
```

## Build SynfigStudio as a Linux64 AppImage

### 1. Customize the Tag (optional)
Eedit `build-synfigstudio.sh`.  
Change the `SYNFIGSTUDIO_TESTING_TAG="testing"` to a custom tag.  
This will permit to make it more personal in the final AppImage file name.  

### 2. Customize the repository and branch (at least the branch!)
You will to define the repository and the branch you want to use (by default _synfig:testing_ instead of _synfig:master_).  

Edit `env-builder-data/build/script/packet/synfigstudio-master.sh`.  

Find `PK_URL="https://github.com/synfig/$PK_DIRNAME.git"` and `PK_GIT_CHECKOUT="origin/testing"`.  

In order to have the latest version of SynfigStudio source code in the official repository,  
 change it as `PK_GIT_CHECKOUT="origin/master"`.  

If you would like to use a custom repository (your own fork?), modify it here:  
 `PK_URL="https://github.com/YOUR_GITHUB_USERNAME/$PK_DIRNAME.git"`.  
Of course you can define another branch if not `master` (or `main`):  
 `PK_GIT_CHECKOUT="origin/YOUR_BRANCH"`

### 3. Generate your AppImage

Return to your base `morevna-builds` directory and run the script with the `linux64` parameter (**don't forget it!**)  

```
./build-synfigstudio.sh linux64
```
Now, you will have to be patient and let the computer work!  
As it works a lot, your computer maybe be a bit unresponsive.

<blockquote><mark>
<b>Warning !</b><br>
The first run take quite a lot of time and disk space.<br>
Ensure that you build only the expected target (linux32/64, win32/64) as each target will have its own Docker image and set of compiled libs.<br>
Don't interrupt it or you will have to clean everything and restart from the beginning.<br>
</mark></blockquote>

### 4. Obtain your AppImage
Once everything has been done (what could go wrong? :P), your produced AppImage is located in `morevna-builds/publish`.  

### 5. Time to cleanup!
The best practice is to clean all the building files between production of the AppImage, it ensures that we are still up-to-date with everything else (the libs, etc)

So we need to clean all the files produces during the construction of Synfig:
```
in /env-builder-data/build/download :

sudo rm -f     synfigetl-master.done
sudo rm -f    synfigcore-master.done
sudo rm -f  synfigstudio-master.done
sudo rm -f  synfigstudio-master-appimage.done

sudo rm -Rf    synfigetl-master
sudo rm -Rf   synfigcore-master
sudo rm -Rf synfigstudio-master
sudo rm -Rf synfigstudio-master-appimage

in /env-builder-data/build/packet/linux-64 :

sudo rm -Rf    synfigetl-master
sudo rm -Rf   synfigcore-master
sudo rm -Rf synfigstudio-master
sudo rm -Rf synfigstudio-master-appimage
```

_Note that the same type of action has to be done for the cleaning of a failed lib compilation, if you don't want to have to restart from scratch._  
_But this will been seen in a more advanced section of this wiki!_

```mermaid
---
title: (Very) basic overview of the build system
---
flowchart TD
    N_Begin(["./build-synfigstudio.sh linux64"]);
    N_RunStartDocker(["Run Docker container\n(builds the Image first if not available)"]);
    N_Native(["Check the required tools\nUpdate/Install missing ones"]);
    N_Dependencies(["Check the required libs\nUpdate/Install missing ones"]);
    N_BuildSynfigCore(["Build SynfigCore"]);
    N_BuildSynfigStudio(["Build SynfigStudio"]);
    N_PackageAppimage(["Package as AppImage"]);

    N_Begin             -- Calls run.sh --> N_RunStartDocker;
    N_RunStartDocker    -- Calls manager.sh with chained parameters
--> N_Native;
    N_Native            --> N_Dependencies;
    N_Dependencies      --> N_BuildSynfigCore;
    N_BuildSynfigCore   --> N_BuildSynfigStudio;
    N_BuildSynfigStudio --> N_PackageAppimage;

    click N_Begin "https://github.com/morevnaproject/morevna-builds/blob/master/build-synfigstudio.sh" "Open build-synfigstudio.sh"
    click N_RunStartDocker "https://github.com/morevnaproject/morevna-builds/blob/master/run.sh" "Open run.sh"
    click N_BuildSynfigCore "https://github.com/morevnaproject/morevna-builds/blob/master/env-builder-data/build/script/packet/synfigcore-master.sh" "Open synfigcore-master.sh"
    click N_BuildSynfigStudio "https://github.com/morevnaproject/morevna-builds/blob/master/env-builder-data/build/script/packet/synfigstudio-master.sh" "Open synfigstudio-master.sh"
    click N_PackageAppimage "https://github.com/morevnaproject/morevna-builds/blob/master/env-builder-data/build/script/packet/synfigstudio-master-appimage.sh" "Open synfigstudio-master-appimage.sh"

```