TDU database structure is not user friendly and modifying it might cause errors leading to game crashes. So, here is a new way to transform any database into a safier, editable state.

Linux users: you'll find scripts to help you with operations below in **scripts/database** directory. 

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

- By hand, hardest way

- With Database Editor GUI (TDUF toolset).


