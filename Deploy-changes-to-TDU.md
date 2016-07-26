## Build release archive (Linux):
2 Packaging scripts exist, select the most appropriate:

        cd tducp-scripts/src/main/shell/build
        ./package-full.sh 
or:

        cd tducp-scripts/src/main/shell/build
        ./package-update.sh
 
- Full package: **package-full.sh**, will create an archive to REPLACE existing TDU files. Please note that the script will require full files to be manually added under **workspace/wip/private/files** tree

- Update package: **package-update.sh**, will create an archive to replace some files, to put Windows installer script and resources to UPDATE existing TDU files.

Both of them include Patch HD settings script, allowing to change Patch HD level from OFF to HDU: **TDUCP-PATCHHD-settings.cmd**.

## Deploy to TDU install
Extract 7z file from **workspace/releases** to TDU install directory. Overwrite all files. Then:

- Full package: run TDU directly

- Update package: run install script from Windows Explorer (**TDUCP-2.00A-install.cmd**), then run TDU.

## Update package: debug install script
Check contents of **logs\TDUCP-install.log** file.