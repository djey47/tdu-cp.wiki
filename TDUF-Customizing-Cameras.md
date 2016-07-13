_Warning: all those features are broken atm. Fix is in progress._

## Prerequisites
TDUF toolset v0.5+ must be installed and working normally. See TDUF thread and **README** in zip archive for details.

## A. Duplicate a single camera set
Given its #id, you can create a brand new camera set from it.

### Syntax:

    CameraTool copy-all-sets -i "cameras.bin" -o "new cameras.bin" -s sourceCameraIdentifier -t newCameraIdentifier

### Steps:
1. Let's take a clean Cameras.bin file; you will find one in latest TDUMT package (xml folder)
1. Identify the number of camera set you want to copy. You can find it with TDUF, TDUMT or TDUPE: let's call it ID1.
1. Decide on the number of new camera set you wanna create. Note that numbers ranging from 1 to 10000 are reserved for genuine TDU. So use higher value; let's call it ID2.
1. Run TDUF, type and execute: CameraTool copy-set -i "path to your cameras.bin" -o "path to new cameras.bin" -s ID1 -t ID2
1. If success, the new cameras.bin file will make a new camera set available, feel free to link it to an existing vehicle slot in CarPhysicsData topic from TDU database (using TDUMT, Installer files, TDUPE....).
1. Rename and move the new cameras.bin to replace one ingame **Euro\Bnk\Database** directory.
1. That's all!
