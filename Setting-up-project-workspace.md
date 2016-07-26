# Requirements

* A PC running Test Drive Unlimited, whose game license was acquired legally
* TDUF Toolset @latest version, please read instructions and download [here](http://forum.turboduck.net/threads/32570-tduf-stable-07-djey-new-tools-and-modding-opportunities)
* p7zip (full), a command line-based archiver ([more info](http://p7zip.sourceforge.net/))
* realpath command-line tool
* Linux users:  _mono-complete_ package to run .NET applications
* (recommended) IntelliJ IDEA with Gradle support, GIT client.

# Steps

## 1. Check all requirements above work correctly

## 2. Install a clean copy of your game
Name directory accordingly, e.g **TDU-CP-TEST**.

## 3. Make a compressed archive of this copy
And keep it at a safe place. It will allow restoring game if anything fails.

## 4. Create your work directory
Desktop is a great place to start.

### Clone this repository
See GitHub instructions on how to fetch TDU-CP. You may use a Git client or download a zip archive to your convenience. 

Your work directory will be under **tdu-cp\workspace**.

### Add original database files
From clean game install, copy all 9 database BNK files to **tdu-cp\database\current**, with following names:
- DB.BNK => original-DB.BNK
- DB_CH.BNK => original-DB_CH.BNK
- DB_FR.BNK => original-DB_FR.BNK
- DB_GE.BNK => original-DB_GE.BNK
- DB_IT.BNK => original-DB_IT.BNK
- DB_JA.BNK => original-DB_JA.BNK
- DB_KO.BNK => original-DB_KO.BNK
- DB_SP.BNK => original-DB_SP.BNK
- DB_US.BNK => original-DB_US.BNK

### Add latest TDUCP files
From most recent TDUCP FULL release, copy  **Euro** directory to **tdu-cp\workspace\wip\files**.

## 5. Link TDU-CP with TDUF binaries
To use Linux/Cygwin scripts, create a symbolic link: 

    ln -s <tduf directory> /opt/apps/tduf

Note: If necessary, /opt/apps/tduf directory can be overriden in **scripts/setEnv.sh** file.

