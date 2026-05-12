morevna-builds UNOFFICIAL wiki
==============================
*because there should be one*

morevna-builds is a fully automated build system based on libs isolated from the host system.  

It permits to build AppImages for Linux32/64, and Nsis installers as well as zip portable version for Win32/64.  

If you want to build *SynfigStudio*, *OpenToonz* or *Papagayong*, simply run the corresponding script and the build system will take in charge everything.  
You can also create your own "recipes" and build you own apps as well.  

Building the *Docker image* for the environment,downloading and building the required *native tools* and *dependencies libs* and then build your app from its repository on GitHub.

<blockquote><mark>
<b>Warning !</b><br>
The first run take quite a lot of time and disk space.<br>
Ensure that you build only the expected target (linux32/64, win32/64) as each target will have its own Docker image and set of compiled libs.
</mark></blockquote>

This wiki will target 3 main roles:
- [[Basic user|Basic User]] (compile one of the apps whose recipe is available)
- Developper (make a recipe for your own app)
- Maintainer (because the Magic requires some Wizards and they are not Immortals)