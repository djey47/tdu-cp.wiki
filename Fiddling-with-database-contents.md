TDU database structure is not user friendly and modifying it might cause errors leading to game crashes. So, here is a new way to transform any database into a safier, editable state.

Linux users: you'll find scripts to help you with operations below in **tducp-scripts/src/main/shell/database** directory. Be sure to **cd** to this before executing scripts below.

Please note that current database and reference ones (1.66A, 1.68B) are already present in JSON format in this repository.

# Database conversion

## From a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool unpack-all -d "<TDU database directory>" -o "<Work directory>"

Then specified Work directory should get all database contents in an extracted state: you'll notice that only a bunch of .JSON files are visible. Please head to "Editing database in JSON format" section to learn what you can do with them.

## Re-create database banks from JSON files

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool repack-all -j "<Work directory>" -o "<Database directory>"


# Editing database in JSON format

Two ways exist:

- By hand, with a proper Text Editor

- With Database Editor GUI (included in TDUF toolset).

# Patching current database for FULL version

## Write your own patch
Useful article: [TDUF Patching System](https://github.com/djey47/tdu-cp/wiki/TDUF-Patching-System)

All JSON patches are stored under **database/patches**.

## Apply patch file(s)
 A new patch has to be run once onto current database. To do so:

- Edit **miniPatches.txt** file with path to JSON file(s) which must be applied
- Launch `./updateDiff.sh`
- When done, current database files will be all modified

# Providing patches for UPDATE version

FULL TDUCP version will provide database bank files to replace an existing TDU install. However, UPDATE version is delivered with patch files only, to keep existing changes.
These patches must be generated before each UPDATE release by running this script:

    cd tducp-scripts/src/main/shell/database
    ./updateDiff.sh

It will generate files under **database/patches/0-ALL-FullUpdate** directory, corresponding to changes between current database VS 1.66A reference.

Notice: **PNJ.mini.json** file must not be taken into account, see **commands.md** file for details.
