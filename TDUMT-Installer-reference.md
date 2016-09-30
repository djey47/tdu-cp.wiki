_WIP_

This article only applies to TDU 'Mod And Play' installers, which have been used by many mods since 2009.

# Files and folders layout
Mod installer comes onto HDD this way:

* **[d] xml**: contains resources required by application
* **[d] patchs**: contains install/uninstall instructions and installed files or packed files
* **[f] ........exe**: installer program
* **[f] DjeFramework1.dll**: required by application
* **[f] image.png**: 640x360 picture used as installer background
* **[f] ModAndPlayDebug.log**: events occured during previous install
* **[f] patch.log**: events occured during previous install (detailed)
* **[f] TduModdingLibrary.dll**: required by application

## Contents of patchs directory

* **[f] install.pch**: install instructions
* **[f] uninstall.pch**: uninstall instructions (optional)
* Other files to be used in install/uninstall process, in the layout you like... provided they correctly match with the paths given in instructions.



