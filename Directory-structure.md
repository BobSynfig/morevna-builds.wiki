<img width="732" height="981" alt="directories" src="https://github.com/user-attachments/assets/b1ddc3e1-6576-4d50-9211-81fe8e573a45" />

> [!NOTE]
> The DOT/Graphviz Source of the graph is available as a comment in the source code of the page

# Directory structure

## morevna-build (Apps build scripts)
Here are the main build scripts, the run.sh (build and/or start Docker) and a few other utilities.  
In order to avoid using more disk space and more time than needed, ensure to call the build scripts with the proper flavor as command line.  
For example: `./build-synfigstudio.sh linux64`  

## /docker (Dockerfile)
Here are the Dockerfiles and build scripts for the Docker images used as environments.  
They replace the former chroot system for more flexibility.  
_You don't have to build them yourself, they will be produced when/if needed._  

## /publish (Produced binaries)
The build scripts will place here the produced binaries for ease of access.

## /env-builder-data/build/script/packet (Build recipes)
Here are the build scripts for every native tool and dependency needed by the system.  
Possibly with additional files in a folder with the same name.  
If you want to add/modify/remove a recipe, it is here.  
> [!WARNING]
> All the other recipe files need to be updated in order to include the new dependency/native tool.  
> All the affected libs/tools using updated recipes will have to be rebuilt.  

Other directories at the same level:
- **common**: helper functions and most important, the Manager, which is used as entrypoint at the start of the Docker container.  
- **include**: basic operations for the recipes, for download, unpack, build, install, as git repository or archive.  
Any of those operations is overridable un the recipes, to adjust to specific needs for a lib/tool.  
- **meson** & **toolchain**: used for cross-compilation to Windows with mingw.  

> [!CAUTION]
> Do not modify the content of these directories!

## /env-builder-data/build/script/download (Download cache)  
_Not present in the repository, created when needed._  
Here are stored the archives or pulled git repositories for the libs/tools.  
They are cached to avoid to have to download them again when there will be updates in the build scripts.  
One copy only, used as source by any Docker container needing them.  

## /env-builder-data/build/script/packet (Tools and dependencies)
_Not present in the repository, created when needed._  
Here, only `Linux64` has been represented, but there also the equivalent for `Linux32` and `mingw`.  
For each flavor, there is a native and a dependencies directory.
- **debian-64-native**: for the native tools which are needed to build but not found in the apt repositories of the Docker image distro.
- **linux64**: the compiled libs used with the current flavor.

Each sub-directory corresponds to a lib/tool.  
Also inside each lib/tool, there are several directories reflecting different steps in unpack/compile/install.  
Some may be empty, a .done file is created as a flag indicating the completion of the stage.  

Here they are by chronologic order:  

- envdeps_release
- envdeps
- envdeps_native
- unpack
- build
- install
- license
- install_release
- env_release

## Troubleshooting
Sometimes, a download or a build may fail.  
Some cleaning will be needed after identification.

There are some commands/verb to use with `run.sh` to do the cleaning (which start a Docker container).  
If you know what you are doing and where to find the faulty packages/directories, you can also do the cleaning manually.  

> [!WARNING]
> All the files produced within the Docker container inherit of root permissions, you will need to use `sudo` to delete them!  

> [!NOTE]
> Everything in _blue directories_ can be safely deleted, but on next start of a build script, the missing parts will be reconstituted.  
 
<!-- DOT/Graphviz Source
digraph directories {
  label="Directory structure\n";
  rankdir=LR;
  labelloc="t";
  compound=true;
  fontname="Ubuntu";
  colorscheme=x11;
  nodesep=0.2;    // Hor. spacing in TD, Ver. in LR
  ranksep=0.3;    // Ver. spacing in TD, Hor. in LR
  //ordering=out; // Force out-edges to be laid out in code order
  node [fontname="Ubuntu", style="filled,rounded", fontsize=8, fillcolor="lightyellow", color="peru"];
  edge [color="#666666", fontname="Ubuntu", fontsize=8];

  N_morevna_builds  [shape=folder, label="morevna-builds",   tooltip="The base folder, with some utilities and main scripts"];

  N_docker          [shape=folder, label="docker",           tooltip="Dockerfile and build instructions for each os flavor"];
  N_linux_32        [shape=folder, label="linux32",          tooltip="linux32 dockerfile"];
  N_linux_64        [shape=folder, label="linux64",          tooltip="linux64 dockerfile"];
  N_mingw           [shape=folder, label="mingw",            tooltip="mingw dockerfile"];
  N_mingw_files     [shape=folder, label="files"             tooltip="install script executed while building mingw dockerfile"];

  N_env_builder_data[shape=folder, label="env-builder-data"  tooltip="everything will be stored here (in build)"];
  N_build           [shape=folder, label="build"             tooltip="everything will be stored here"];
  N_script          [shape=folder, label="script"            tooltip="Here are all the scripts of \"recipes\" for building libs, tools and apps"];
  N_download        [shape=folder, label="download",         tooltip="Here are downloaded the source packages", fillcolor="lightskyblue1", color="lightskyblue"];
  N_packet          [shape=folder, label="packet"            tooltip="Here are the BUILT dependencies and native tools", fillcolor="lightskyblue1", color="lightskyblue"];

  N_samplelib       [shape=folder, label="samplelib-x.y.z"   fillcolor="lightskyblue1", color="lightskyblue", tooltip="Libs sources are downloaded here\nin folders defined in recipes"];
  N_debian_64_native[shape=folder, label="debian-64-native", fillcolor="lightskyblue1", color="lightskyblue", tooltip="Here are the native tools used in container"];
  N_linux64         [shape=folder, label="linux64",          fillcolor="lightskyblue1", color="lightskyblue", tooltip="Here are the compiled/installed dependencies"];
  //N_debian_32_native[shape=folder, label="debian-32-native", fillcolor="lightskyblue1", color="lightskyblue", tooltip="Here are the native tools used in container"];
  //N_linux32         [shape=folder, label="linux32",          fillcolor="lightskyblue1", color="lightskyblue", tooltip="Here are the compiled/installed dependencies"];

  N_log             [shape=folder, label="log",              tooltip="Logs"];
  N_publish         [shape=folder, label="publish",          tooltip="Output directory where are published the builds"];
  N_util            [shape=folder, label="util",             tooltip=""];


  N_S_common        [shape=folder, label="common",           tooltip="Manager and helpers"];
  N_S_include       [shape=folder, label="include",          tooltip="Some \"ingredients\" to build the \"recipes\""];
  N_S_meson         [shape=folder, label="meson",            tooltip="Meson scripts for wine/mingw"];
  N_S_packet        [shape=folder, label="packet",           tooltip="Here live the recipes"];
  N_S_toolchain     [shape=folder, label="toolchain",        tooltip="Toolchain for wine/mingw"];

  // --- GLOBAL LINKS ---
  N_morevna_builds   -> { N_docker; N_env_builder_data; N_log; N_util;}
  N_morevna_builds   -> N_publish;
  N_env_builder_data -> N_build;

 
  N_build    -> { N_script; N_download; N_packet;}
  N_script   -> { N_S_common; N_S_include; N_S_meson; N_S_packet; N_S_toolchain; }
  N_download -> N_samplelib;
  N_packet   -> { N_debian_64_native; N_linux64; }
  //N_packet   -> { N_debian_32_native; N_linux32; }

  subgraph cluster_APP_BUILD_SCRIPTS{
    label="Apps build scripts"; labelloc="t";
    style="filled,rounded"; penwidth=3;
    color="#FF6B6B"; fillcolor="pink";
    N_morevna_builds;
  }
  subgraph cluster_PUBLISH{
    label="Produced binaries"; labelloc="t";
    style="filled,rounded"; penwidth=3;
    color="#FFB300"; fillcolor="#FFE66D";
    N_publish;
  }
  subgraph cluster_S_Packet{
    label = "Build recipes"; labelloc="t";
    style="filled,rounded"; penwidth=3;
    color="#FF6B6B"; fillcolor="pink";
    N_S_packet;
  }
  subgraph cluster_DOCKERFILES{
    label="Dockerfile"; labelloc="t";
    style="filled,rounded"; penwidth=3;
    color="#FFB300"; fillcolor="#FFE66D";
    { rank=same; N_mingw -> N_linux_64 -> N_linux_32 [style=invis] } //Reversed order???
    N_docker -> { N_linux_32, N_linux_64, N_mingw }
    N_mingw  -> N_mingw_files; 
  }
  /*
  subgraph cluster_LINUX32{
        label = "Linux 32 Tools and\nDependencies"; labelloc="t";
        style="filled,rounded"; penwidth=3;
        color="paleturquoise"; fillcolor="paleturquoise1";
    { rank=same; N_linux32 -> N_debian_32_native [style=invis];} //Reversed order???
    N_debian_32_native;
    N_linux32;
  }*/
  subgraph cluster_LINUX64{
    label="Linux 64 Tools and\nDependencies"; labelloc="t";
    style="filled,rounded"; penwidth=3;
    color="paleturquoise"; fillcolor="paleturquoise1";
    { rank=same; N_linux64 -> N_debian_64_native [style=invis]; } //Reversed order???
    N_debian_64_native;
    N_linux64;
  }
  subgraph cluster_DOWNLOAD_CACHE{
    label = "Download cache";
    style="filled,rounded"; penwidth=3;
    color="paleturquoise"; fillcolor="paleturquoise1";
    N_download;
    N_samplelib;
  }

}
-->