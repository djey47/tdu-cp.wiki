Mini-patch concept is brought by TDUF, to replace TDUMT abilities (concerning database contents).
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
Described by the _type_ item:

              "type" : "UPDATE"

* **DELETE**: removes an entry
* **MOVE**: moves a line to N steps upwards or downwards
* **UPDATE**: changes entry contents if it exists, creates it otherwise
* **DELETE_RES**: removes a particular resource
* **UPDATE_RES**: changes resource value if it exists, creates it otherwise.

### Specifying line to delete / move / update
Use ONE of following items, according to your case:

* If REF available (e.g in CAR_PHYSICS), a single line or resource can be found using this item:

        "ref" : "63698541"
_^ Example above will affect single entry having 63698541 for REF._

* Using filter, when REF is not available (e.g in CAR_RIMS), one or more entries can be found using this structure:

        "filter" : [
            {
                "rank" : 1,
                "value" : "63698541"
            },
            {
                "rank" : 2,
                "value" : "1000000215"
            }
        ]
_^ Example above will affect any entry having 63698541 for first item AND 1000000215 for second item._

### New/updated values
* For resource, use _value_ item:

              "value" : "Zagato"

* For complete entry, use _values_ item:

              "values" : [ "63698541", .... ]

* For some parts of entry, use _partialValues_ item:

        "partialValues" : [
            {
                "rank" : 103,
                "value" : "105"
            }
        ]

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
4. Choose patch file to be created.