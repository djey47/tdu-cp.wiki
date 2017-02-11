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

### DatabaseEditor 

1. Toolbar: **Import>TDUF patch**
2. Choose patch file

## Generating mini-patch from a database

### DatabaseEditor 

1. Toolbar: **Export>TDUF patch**
2. Choose entries to export (none selected = all exported)
3. Choose fields to export (none selected = all exported)
4. Choose patch file to be created.
