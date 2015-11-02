TDU database structure is not user friendly and modifying it might cause errors leading to game crashes. So, here is a new way to transform any database into an editable state.

# Database conversion

## Extract full database from a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool unpack-all -d "<TDU database directory>" -o "<Work directory>"

Then specified Work directory should get all database contents in an extracted state.

## Re-create database banks from a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool repack-all -d "<TDU database directory>" -o "<Work directory>"


# Editing database in JSON format
