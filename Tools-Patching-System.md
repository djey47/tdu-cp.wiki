## Mini-patch reference

### Sample file



### Actions

* **DELETE**
* **MOVE**
* **UPDATE**
* **UPDATE_RES**



## Applying mini-patch



### Command line 

1. TDU database must be extracted to JSON format
2. Start _TDUF-cli.cmd_
3. Execute:

        DatabaseTool apply-patch -j <preparedDatabaseDirectory> -p <patchFileName> 

### DatabaseEditor 

1. Start _TDUF-cli.cmd_
2. Load database if necessary
3. Toolbar: **Import>TDUF patch**

### Installer

_Coming soon_

## Generating mini-patch