## Build release archive (Linux/CygWin):
**2 Packaging scripts exist, select the most appropriate for you**

        cd scripts/build
        ./package-full.sh 
OR

        ./package-update.sh 

- Full package: **package-full.sh**, will create an archive to REPLACE existing TDU files.

- Update package: **package-update.sh**, will create an archive to replace some files, to put Windows installer script and resources to UPDATE existing TDU files.

## Deploy to TDU install
Extract 7z file from **workspace/releases" to TDU install directory. Overwrite all files. Then:

- Full package: run TDU directly

- Update package: run install script from Windows Explorer (**TDUCP-2.00A-install.cmd**), then run TDU.

## Update package: debug install script
Check contents of **TDUCP-install.log** file.