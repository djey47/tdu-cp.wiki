_Available from TDUF 1.11.0_
Mini-patch concept is brought by TDUF, to replace and enhance TDUMT abilities (concerning cameras contents).
Patch description is done via a different file format that is JSON. 

You'll find more info about JSON format [here](https://www.tutorialspoint.com/json/json_overview.htm).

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

### Specifying camera set identifier to update

        "ref" : "63698541"
_^ Example above will affect single entry having 63698541 for REF._

### New/updated values
* For resource, use _value_ item:

              "value" : "Zagato"

* For complete entry, use _values_ item:

              "values" : [ "63698541", .... ]


### Smart Patching System (SPS)
This feature allows you to use placeholders instead of real data in following items: **ref**, **value**, **values**.

A placeholder is a convenient way to provide data without knowing exact value at the time your patch is created. That exact value can be given later by a properties file, with name matching your mini patch one.

e.g a _patch.mini.json_ file with placeholder,

    {
        "changes" : [
          {
              "type" : "UPDATE_RES",
              "topic" : "CAR_PHYSICS_DATA",
              "ref" : "{MYREF}",
              "value" : "{MYNAME}"              
          }
        ]
    }

Corresponding property file: _patch.mini.json.properties_,

    MYREF=7856580
    MYNAME=Zagato

When applying patch file above, contents of property file will be used to fill templates with provided values.

#### Special behaviour

- When a placeholder does not have a value in property file:

    - If it's a **ref** item, it will be automatically generated. It will thus create a new resource or entry

    - If it's a particular placeholder (as **CARID**), it will be automatically generated

    - If it's a **value** item (or part of **values**, **partialValues** items), the patch can't be applied.

- To watch generated values after applying patch, have a look at _effective-patch.mini.json.properties_ file.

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

## Generating mini-patch from a database

### Command line 
1. TDU database must be extracted to JSON format
2. Execute:

        DatabaseTool gen-patch -j <extractedDirectory> -p <patchFileName> -t <topic> -r <REFs> -f <fields>

, where:
* _patchFileName_ is name and location to generated file
* _topic_ is one of the following: AFTERMARKET_PACKS, CAR_PHYSICS_DATA, CAR_COLORS, RIMS, etc.
* _REFs_ is a range of entry references to be included, e.g "632567900" or "632567900,652567900"
* _fields_ is a range of field numbers to be included in a partial patch, e.g "1" or "1,2,3,10"

### DatabaseEditor 

1. Toolbar: **Export>TDUF patch**
2. Choose entries to export (none selected = all exported)
3. Choose fields to export (none selected = all exported)
4. Choose patch file to be created.

## Compatibility with first gen tools

### Applying a TDUPE performance pack (.tdupk)
1. TDU database must be extracted to JSON format
2. Execute:

        DatabaseTool apply-tdupk -j <extractedDirectory> -p <packFileName> -r <REF> -f <fields>

, where:
* _packFileName_ is name and location to source TDUPE file
* _topic_ is one of the following: AFTERMARKET_PACKS, CAR_PHYSICS_DATA, CAR_COLORS, RIMS, etc.
* _REF_ is an entry reference to apply performance pack to. Not required, defaults to reference in tdupk file.

### Generating mini-patch from/to TDUMT (.pch) files

If provided TDUF patch as source, a PCH file will be generated. And vice-versa.

Execute:

      DatabaseTool convert-patch -p <patchFileName>

, where _patchFileName_ is name and location to source patch file.


