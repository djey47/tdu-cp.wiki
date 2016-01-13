# Requirements

* A PC running Test Drive Unlimited, whose game license was acquired legally
* TDUF Toolset @latest version, please read instructions and download [here](http://forum.turboduck.net/threads/32570-tduf-stable-07-djey-new-tools-and-modding-opportunities)
* For now, an advanced database editor is available as a separate package for testing purposes. If interested, you will find it [here](http://forum.turboduck.net/threads/33251-tduf-alpha-10-database-editor)
* (recommended) A git client, like [[Atlassian's SourceTree|https://www.atlassian.com/software/sourcetree/overview/]] or command-line based.

# Steps

## 1. Check all requirements above work correctly

## 2. Install a clean copy of your game
Name directory accordingly, e.g TDU-CP-TEST.

## 3. Make a compressed archive of this copy
And keep it at a safe place. It will allow restoring game if anything fails.

## 4. Create your work directory
Desktop is a great place to start.

### Clone this repository
See GitHub instructions on how to fetch TDU-CP. You may use a Git client or download a zip archive to your convenience. 

Your work directory will be under **tdu-cp\workspace**.

## 5. Link TDU-CP with TDUF binaries
To use Linux/Cygwin scripts, create a symbolic link: 

    ln -s <tduf directory> /opt/apps/tduf

Note: If necessary, /opt/apps/tduf directory can be overriden in **scripts/setEnv.sh** file.

