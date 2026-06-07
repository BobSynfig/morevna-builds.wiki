# "Include" directory

In order to avoid repeating standard build functions, the recipe files define some environment variables and use standard instructions that can be found in "**_Include_**" directory (using the "**_source_**" instruction).  
In case of need, some hooks and functions can be overridden afterwards if predefined functions are missing some specific adjustments.  

The default build is based on _**autotools**_ (_configure_/_make_/_make install_).  
More recent libraries from the GNOME ecosystem now require _**meson**_.  

Files in blue are part of the standard morevna-builds, and **specific** for _git_ and _archives_.  
Files in pink are **common** for both _git_ and _archives_.  
Files in green are newly introduced for building with _**meson**_ (_archives_ only at the moment), blue and pink files are untouched in the process.  

_**inc-pkall-none.sh**_ is defining the standard functions, hooks and variables.  

Note that the files of the 2 first columns are only used as "routing" for the squence of build instructions.  
Only the files of the third column are effectively doing tasks.  
Do not modify these files directly, only override in recipes if necessary.  

---
<img width="159" height="115" alt="include_none" src="https://github.com/user-attachments/assets/d097076e-63d3-4f2e-897c-5d8a69a565b0" />  

The base (not to be used)  

---
<img width="464" height="448" alt="include_autotools_archive" src="https://github.com/user-attachments/assets/121ccc39-689c-4469-993f-796ca3292904" />  

Autotools with archives (`source $INCLUDE_SCRIPT_DIR/inc-pkall-default.sh`)  

---
<img width="441" height="448" alt="include_autotools_git" src="https://github.com/user-attachments/assets/b8e8e565-96d2-4c70-82d7-c9778834921a" />  

Autotools with git source (`source $INCLUDE_SCRIPT_DIR/inc-pkall-git.sh`)  

--- 
<img width="463" height="448" alt="include_meson_archive" src="https://github.com/user-attachments/assets/95304886-1d09-445a-b0ff-2a81230416cd" />  

Meson with archives (`source $INCLUDE_SCRIPT_DIR/inc-pkall-meson.sh`)  
