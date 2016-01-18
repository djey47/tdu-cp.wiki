## Mini-patch reference

### Sample file
_TODO_

### Actions
* **DELETE**
* **MOVE**
* **UPDATE**
* **UPDATE_RES**

## Applying mini-patch

### Command line 

1. TDU database must be extracted to JSON format
2. Execute:

        DatabaseTool apply-patch -j <preparedDatabaseDirectory> -p <patchFileName> 

### DatabaseEditor 

1. Toolbar: **Import>TDUF patch**
2. Choose patch file

### Installer

_Coming soon_

## Generating mini-patch

### Command line 
1. TDU database must be extracted to JSON format
2. Execute:

        DatabaseTool apply-patch -j <preparedDatabaseDirectory> -p <patchFileName> 

### DatabaseEditor 

1. Toolbar: **Export>TDUF patch**
2. Choose entries to export (none selected = all exported)
3. Choose fields to export (none selected = all exported)
2. Choose patch file to be created.
