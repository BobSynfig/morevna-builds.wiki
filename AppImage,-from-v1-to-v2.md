<img width="621" height="680" alt="AppImage-v1-v2" src="https://github.com/user-attachments/assets/aa0016e9-e87c-4e45-bd0a-9da8e46118d6" />

> [!NOTE]
> The DOT/Graphviz Source of the graph is available as a comment in the source code of the page

# AppImage, from v1 to v2

## Comparison

| File | .appimage (v1) | .AppImage (v2) |
| ---- | -------------- | -------------- |
| AppRun | Binary<br>uses .desktop to start | Script<br>points to the main binary |
| synfigstudio.desktop | points to the main script/binary<br>(/usr/bin/launch.sh) | for integration (by an external tool)<br>(/usr/bin/launch.sh) |
| /usr/bin/launch.sh | main script with environment variable<br>internally points to _synfigstudio.wrapper_ | main script with environment variable<br>internally points to _synfigstudio_ |
| /usr/bin/synfigstudio.wrapper<br>(desktopintegration) | proposes integration<br>starts /usr/bin/synfigstudio | _unused/obsolete_ |
| /usr/bin/synfigstudio | main binary | main binary |

In v2, desktop integration is made with external tools, so we skip this file which was used in v1.  
Tools like [appimagelauncher](https://appimagelauncher.com/) should be used instead.  

AppRun is now a script pointing to the main script/binary instead of a binary using the .desktop  

## Modifications

### AppRun

Create it and make it executable.  
Move it inside `/morevna-builds/env-builder-data/build/script/packet/synfigstudio-master-appimage.files/`  

```bash
#!/bin/sh

#Absolute path of temp folder of the AppImage
HERE="$(dirname "$(readlink -f "$0")")"

# (Optional) Export necessary environment variables if needed
export LD_LIBRARY_PATH="$HERE/usr/lib:$LD_LIBRARY_PATH"
export PATH="$HERE/usr/bin:$PATH"

# Start directly your main binary
exec "$HERE/usr/bin/launch.sh" "$@"
```

### launch.sh

Edit the original launch (inside `/morevna-builds/env-builder-data/build/script/packet/synfigstudio-master-appimage.files/`)

- `--appimage-exec` will not be possible with AppImage v2, as all `--appimage-*` are reserved in the source code.  
  Let's use `--exec` instead

Find
```bash
if [ "$1" = "--appimage-exec" ]; then
```
replace with
```bash
if [ "$1" = "--exec" ]; then

```

- Remove the reference to `synfigstudio.wrapper` and call directly the `synfigstudio` binary

Find
```bash
	if ! "$BASE_DIR/bin/synfigstudio.wrapper" "$@"; then
```
replace with
```bash
	if ! "$BASE_DIR/bin/synfigstudio" "$@"; then
```

### synfigstudio-master-appimage.sh

In the recipe `/morevna-builds/env-builder-data/build/script/packet/synfigstudio-master-appimage.sh`

- Change appimagekit to appimagetool

Find (4 lines)
```bash
DEPS_NATIVE="appimagekit-master"

PK_APPIMAGEKIT_DIR=$PACKET_DIR/appimagekit-master/
PK_APPDIR_NAME="synfigstudio"
```
and replace with (3 lines)
```bash
DEPS_NATIVE="appimagetool-master"

PK_APPDIR_NAME="synfigstudio"
```
- Let's use our supplied AppRun

Find (2 lines)
```bash
    cp --remove-destination "$ENVDEPS_NATIVE_PACKET_DIR/bin/AppRun" "$APPDIR/" || return 1
    cp --remove-destination "$ENVDEPS_NATIVE_PACKET_DIR/bin/desktopintegration" "$APPDIR/usr/bin/synfigstudio.wrapper"|| return 1
```
and replace with (1 line)
```bash
    cp --remove-destination "$FILES_PACKET_DIR/AppRun" "$APPDIR/" || return 1
```

Find (2 lines)
```bash
    rm -f "$INSTALL_RELEASE_PACKET_DIR/$PK_APPDIR_NAME.appimage" || return 1
    AppImageAssistant "$APPDIR" "$INSTALL_RELEASE_PACKET_DIR/$PK_APPDIR_NAME.appimage" || return 1
```
and replace with
```bash
    rm -f "$INSTALL_RELEASE_PACKET_DIR/$PK_APPDIR_NAME.AppImage" || return 1
    appimagetool.AppImage \
      --no-appstream \
      --comp zstd \
      --runtime-file "$ENVDEPS_NATIVE_PACKET_DIR/bin/runtime" \
      "$APPDIR" \
      "$INSTALL_RELEASE_PACKET_DIR/$PK_APPDIR_NAME.AppImage" \
    || return 1

```

### appimagetool-master.sh

Create this recipe `/morevna-builds/env-builder-data/build/script/packet/appimagetool-master.sh`

```bash
PK_DIRNAME="appimagetool"

# Here are all the possibilities, for pkdownload which download every binary
PK_ARCHIVE1_32="appimagetool-i686.AppImage"
PK_ARCHIVE2_32="runtime-i686"
PK_URL1_32="https://github.com/AppImage/appimagetool/releases/download/continuous/$PK_ARCHIVE1_32"
PK_URL2_32="https://github.com/AppImage/type2-runtime/releases/download/continuous/$PK_ARCHIVE2_32"

PK_ARCHIVE1_64="appimagetool-x86_64.AppImage"
PK_ARCHIVE2_64="runtime-x86_64"
PK_URL1_64="https://github.com/AppImage/appimagetool/releases/download/continuous/$PK_ARCHIVE1_64"
PK_URL2_64="https://github.com/AppImage/type2-runtime/releases/download/continuous/$PK_ARCHIVE2_64"


# Here are built the names according the bitness
if [ "$ARCH" = "32" ]; then
    PK_ARCHIVE1=$PK_ARCHIVE1_32
    PK_ARCHIVE2=$PK_ARCHIVE2_32
else
    PK_ARCHIVE1=$PK_ARCHIVE1_64
    PK_ARCHIVE2=$PK_ARCHIVE2_64
fi

source $INCLUDE_SCRIPT_DIR/inc-pkall-default.sh

pkdownload() {
    wget -c "$PK_URL1_32"  -O "$PK_ARCHIVE1_32" || curl -L "$PK_URL1_32"  -o "$PK_ARCHIVE1_32"  || return 1
    wget -c "$PK_URL2_32"  -O "$PK_ARCHIVE2_32" || curl -L "$PK_URL2_32"  -o "$PK_ARCHIVE2_32"  || return 1
    wget -c "$PK_URL1_64"  -O "$PK_ARCHIVE1_64" || curl -L "$PK_URL1_64"  -o "$PK_ARCHIVE1_64"  || return 1
    wget -c "$PK_URL2_64"  -O "$PK_ARCHIVE2_64" || curl -L "$PK_URL2_64"  -o "$PK_ARCHIVE2_64"  || return 1
}

pkunpack() {
    if ! (copy "$DOWNLOAD_PACKET_DIR/$PK_ARCHIVE1" "$UNPACK_PACKET_DIR/"); then
        return 1
    fi
    if ! (copy "$DOWNLOAD_PACKET_DIR/$PK_ARCHIVE2" "$UNPACK_PACKET_DIR/"); then
        return 1
    fi
}

pkbuild() {
    return 0
}

pkinstall() {
    [ ! -d "$INSTALL_PACKET_DIR" ] || rm -rf "$INSTALL_PACKET_DIR"
    mkdir -p "$INSTALL_PACKET_DIR/bin"

    if ! (    cp --remove-destination "$UNPACK_PACKET_DIR/$PK_ARCHIVE1" "$INSTALL_PACKET_DIR/bin/appimagetool.AppImage" \
           && cp --remove-destination "$UNPACK_PACKET_DIR/$PK_ARCHIVE2" "$INSTALL_PACKET_DIR/bin/runtime" \
           && chmod a+x "$INSTALL_PACKET_DIR/bin/appimagetool.AppImage" \
           && chmod a+x "$INSTALL_PACKET_DIR/bin/runtime" ); then
       return 1
    fi
    
    cd "$INSTALL_PACKET_DIR"
    if ! pkhook_postinstall; then
        return 1
    fi
}
```

### appimagetool-master.sh

In the recipe `/morevna-builds/build-synfigstudio.sh`  
Modify the extension `.appimage` to `.AppImage` (2 occurences)  

Find
```bash
    local TEMPLATE=`gen_name_template "SynfigStudio" "$SYNFIGSTUDIO_TESTING_TAG" "$PLATFORM" "$ARCH" ".appimage"`
    "$PUBLISH_DIR/publish.sh" \
        "synfigstudio" \
        "$TEMPLATE" \
        "$PACKET_BUILD_DIR/$PLATFORM-$ARCH/synfigstudio-master-appimage/install_release" \
        "*.appimage" \
        "$PACKET_BUILD_DIR/$PLATFORM-$ARCH/synfigstudio-master-appimage/envdeps_release/version-synfigstudio-master"
```
replace with
```bash
    local TEMPLATE=`gen_name_template "SynfigStudio" "$SYNFIGSTUDIO_TESTING_TAG" "$PLATFORM" "$ARCH" ".AppImage"`
    "$PUBLISH_DIR/publish.sh" \
        "synfigstudio" \
        "$TEMPLATE" \
        "$PACKET_BUILD_DIR/$PLATFORM-$ARCH/synfigstudio-master-appimage/install_release" \
        "*.AppImage" \
        "$PACKET_BUILD_DIR/$PLATFORM-$ARCH/synfigstudio-master-appimage/envdeps_release/version-synfigstudio-master"
```


<!-- DOT/Graphviz Source
digraph AppImage_v1_v2 {
  label="SynfigStudio AppImage V1 vs V2\nComparison of application launches\n";
  rankdir=LR;
  newrank=true; // Needed for rank=same with clusters
  labelloc="t";
  compound=true;
  fontname="Ubuntu";
  colorscheme=x11;
  nodesep=0.2;    // Hor. spacing in TD, Ver. in LR
  ranksep=0.3;    // Ver. spacing in TD, Hor. in LR
//ordering=out; // Force out-edges to be laid out in code order
  node [fontname="Ubuntu", style="filled,rounded", fontsize=8, fillcolor="lightyellow", color="peru"];
  edge [color="#666666", fontname="Ubuntu", fontsize=8];
//---------------------------------------------
  N_ssdesktop_v2    [label="synfigstudio.desktop\n(exec launch.sh)", fillcolor="PINK",          color="#FF6B6B",      shape=note, tooltip=".desktop file, no matter its name"]
  N_apprun_v2       [label="AppRun\n(script)",                       fillcolor="PINK",          color="#FF6B6B",      shape=note, tooltip="The AppRun is a script to run the main binary or entry point"]
  N_launchsh_v2     [label="launch.sh\n",                            fillcolor="PINK",          color="#FF6B6B",      shape=note, tooltip="permits to define environment variables and redirects to internal binaries"]
  N3_others_v2      [label="others...",                              fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="other binaries which can be called directly"]
  N2_synfig_v2      [label="synfig",                                 fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="synfig binary"]
  N1_synfigstudio_v2[label="synfigstudio",                           fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="synfigstudio binary"]

  invis_node1_v2    [shape=point, style=invis, width=1.0, fixedsize=true];
  invis_node2_v2    [shape=point, style=invis, width=1.0, fixedsize=true];
  invis_node3_v2    [shape=point, style=invis, width=1.0, fixedsize=true];

  subgraph cluster_AppImage_v2{
    label=".AppImage (v2) AppDir";
    style="filled,rounded";
    penwidth=3;
    color="paleturquoise";
    fillcolor="paleturquoise1";
    N_apprun_v2
    N_ssdesktop_v2

    subgraph cluster_usr_bin_v1{
      label="\\usr\\bin\\";
      fillcolor="lightyellow";
      color="peru";

      N3_others_v2
      N2_synfig_v2
      N1_synfigstudio_v2
      N_launchsh_v2

      invis_node1_v2
      invis_node2_v2
      invis_node3_v2
      N_launchsh_v2 -> invis_node1_v2 -> N1_synfigstudio_v2 [style=invis]
      N_launchsh_v2 -> invis_node2_v2 -> N2_synfig_v2       [style=invis]
      N_launchsh_v2 -> invis_node3_v2 -> N3_others_v2       [style=invis]
    }
  }

  N_apprun_v2    -> N_launchsh_v2
  N_launchsh_v2  -> N1_synfigstudio_v2
  N_launchsh_v2  -> N2_synfig_v2
  N_launchsh_v2  -> N3_others_v2
 

//---------------------------------------------

  N_ssdesktop_v1    [label="synfigstudio.desktop\n(exec launch.sh)",     fillcolor="PINK",          color="#FF6B6B",      shape=note, tooltip=".desktop file, no matter its name"]
  N_apprun_v1       [label="AppRun\n(binary)",                           fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="The old AppRun was a binary"]
  N_launchsh_v1     [label="launch.sh\n",                                fillcolor="PINK",          color="#FF6B6B",      shape=note, tooltip="permits to define environment variables and redirects to internal binaries"]
  N3_others_v1      [label="others...",                                  fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="other binaries which can be called directly"]
  N2_synfig_v1      [label="synfig",                                     fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="synfig binary"]
  N1_synfigstudio_v1[label="synfigstudio",                               fillcolor="LIGHTSKYBLUE1", color="LIGHTSKYBLUE", shape=note, tooltip="synfigstudio binary"]
  N1_sswrapper_v1   [label="synfigstudio.wrapper\n(desktopintegration)", fillcolor="PINK",          color="#FF6B6B",      shape=note, tooltip="this wrapper is removed in v2 because of separation of concerns"]

  invis_node1_v1    [shape=point, style=invis, width=1.0, fixedsize=true];
  invis_node2_v1    [shape=point, style=invis, width=1.0, fixedsize=true];


  subgraph cluster_appimage_v1{
    label=".appimage (v1) AppDir";
    style="filled,rounded";
    penwidth=3;
    color="paleturquoise";
    fillcolor="paleturquoise1";
  
    N_apprun_v1
    N_ssdesktop_v1

    subgraph cluster_usr_bin_v1{
      label="\\usr\\bin\\";
      fillcolor="lightyellow";
      color="peru";
      N3_others_v1 [tooltip="called through launcher.sh"]
      N2_synfig_v1
      N1_synfigstudio_v1
      N1_sswrapper_v1      
      N_launchsh_v1
      
      invis_node1_v1
      invis_node2_v1
      N_launchsh_v1 -> invis_node1_v1 -> N2_synfig_v1 [style=invis]
      N_launchsh_v1 -> invis_node2_v1 -> N3_others_v1 [style=invis]
    }
  }

  N_apprun_v1     -> N_ssdesktop_v1
  N_ssdesktop_v1  -> N_launchsh_v1
  N_launchsh_v1   -> N1_sswrapper_v1
  N1_sswrapper_v1 -> N1_synfigstudio_v1 

  N_launchsh_v1  -> N2_synfig_v1
  N_launchsh_v1  -> N3_others_v1

//---------------------------------------------

{rank=same; N_apprun_v1;        N_apprun_v2;       }
{rank=same; N_launchsh_v1;      N_launchsh_v2;     }
{rank=same; N_ssdesktop_v1;     N_ssdesktop_v2;    }
{rank=same; N1_synfigstudio_v1; N1_synfigstudio_v2;}

}
-->