Mini-patch concept is brought by TDUF, to replace TDUMT incomplete parching system concerning database contents.
Patch description is done via a different file format that is JSON. 

## Mini-patch reference

### Sample file
A mini-patch file may contain one or more change actions.

    {
        "changes" : [
          {
              "type" : "UPDATE",
              "topic" : "CAR_PHYSICS_DATA",
              "ref" : "63698541",
              "values" : [ "63698541", .... ]              
          },
          {
              "type" : "UPDATE_RES",
              "topic" : "CAR_PHYSICS_DATA",
              "ref" : "7856580",
              "value" : "Zagato"              
          }
        ]
    }

    

### Actions
* **DELETE**: removes an entry
* **MOVE**: moves a line to N steps upwards or downwards
* **UPDATE**: changes entry contents if it exists, creates it otherwise
* **DELETE_RES**: removes a particular resource
* **UPDATE_RES**: changes resource value if it exists, creates it otherwise.

### Specifying line to delete / move / update
* If REF available
* Using filter

### New values
* For resource
* For complete entry
* For some parts of entry

### Real world examples
_TODO_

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

### From TDUPE (.tdupk)
_TODO_

### From TDUMT (.pch)
_TODO_

### Command line 
1. TDU database must be extracted to JSON format
2. Execute:

        DatabaseTool gen-patch -j <preparedDatabaseDirectory> -p <patchFileName> -t <topic> -r <REFs> -f <fields>

### DatabaseEditor 

1. Toolbar: **Export>TDUF patch**
2. Choose entries to export (none selected = all exported)
3. Choose fields to export (none selected = all exported)
2. Choose patch file to be created.
