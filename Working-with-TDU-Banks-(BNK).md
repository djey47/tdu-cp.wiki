Most of game contents can't be modified directly as you would do in a regular work environment from Windows Explorer; you have to unpack interesting files from bigger ones (called Banks) first.
You will need TDUF toolset to achieve this.

# Extract contents to work directory.

From TDUF Command Line Interpreter, type and run: 

    FileTool unpack -i <File.Bnk> -o <Work directory>


# Repack to updated BNK file

From TDUF Command Line Interpreter, type and run: 

    FileTool repack -i <Work directory> -o <File.Bnk>
