Most of game contents can't be modified directly as you would do in a regular work environment from Windows Explorer; you have to unpack interesting files from bigger ones (called Banks) first.
You will need TDUF toolset to achieve this.

# Database banks

## Extract full database from a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool unpack-all -d "<TDU database directory>" -o "<Work directory>"

Then specified Work directory should get all database contents in an extracted state.

## Re-create database banks from a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool repack-all -d "<TDU database directory>" -o "<Work directory>"
Type an



# Other banks

## Extract contents to work directory.



## Repack updated BNK file