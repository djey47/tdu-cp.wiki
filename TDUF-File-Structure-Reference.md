File structures are very important; they give ability to parse TDU files and read/write contents. We'll see below how structures do look like.

## Example:

    {
      "name": "TDU BTRQ (BinaryTorque?)",
      "littleEndian": true,
      "cryptoMode": 1,
      "fields": [
        {
          "name": "entryCount",
          "type": "INTEGER",
          "signed": true,
          "size": 4
        },
        {
          "name": "gap1",
          "type": "GAP",
          "size": 4
        },
        {
          "name" : "graph",
          "type" : "REPEATER",
          "size" : "?entryCount?-1",
          "subFields" : [
            {
              "name": "torqueNm",
              "type": "FPOINT",
              "size": 4
            },
            {
              "name": "engineSpeed",
              "type": "FPOINT",
              "size": 4
            }
          ]
        },
        {
          "name": "gap2",
          "type": "GAP",
          "size": 4
        },
        {
          "name": "unknown",
          "type": "UNKNOWN"
        }
      ]
    }

## First level information reference:
**name** : to identify file you want to decode
**littleEndian** : true/false, indicates byte order - most of TDU files are little endian
**cryptoMode** : in case of encrypted file, indicates the encryption mode used - 0=Savegames, 1=Others (db, btrq...)
**fields** : list of fields contained in this TDU file (see Field reference below)

Note that **cryptoMode** set to 0 or 1 will make file to be automatically encrypted/decrypted by FileTool, so you won't have to.

## Field/Subfield reference:
**name** : give clearest meaning as possible - must be unique !
**type** : one of predefined values indicating data kind (see Field types below)
**signed** : (from version 0.6.0) true if value should be signed, false otherwise. When absent, value is considered as unsigned.
**size** : number of bytes used by this field (see Size tricks below)
**subFields** : used when field type is a REPEATER, list of repeated fields

## Field types:
**TEXT** : clear text data
**INTEGER** : an integer, numeric value (e.g.: 53)
**FPOINT** : a floating-point, numeric value (e.g : 235,6547)
**GAP** : an area filled with 0's
**UNKNOWN** : to be discovered still
**REPEATER** : embeds a list of complex values (with their own layout)

## Size tricks:
- **Size** attribute is basically the number of bytes used by corresponding field, but with some exceptions:
When **UNKNOWN** field type, it is not mandatory - if omitted, the field is expected to occupy all remaining bytes in file.
When **REPEATER**, its meaning is the count of repeated items.
When **REPEATER**, it's not mandatory either - if omitted, the sub-items are expected to be repeated till the end of the file.
Important: when **INTEGER** field type, only supported values are 1 or 2 or 4. 
When **FPOINT** field type, 2 or 4 are supported.

- Value of this attribute may also be a formula
e.g : 

    size: "=(2+3)*6" 

will be interpreted as 30.

- A formula may contain a reference to a previously read field
e.g size: "=5*?fieldName?" will interpret it as 30, as long a field named fieldName has been read before and has a value of 6.

Please note:
- Field reference writes itself as field name declared earlier in structure, surrounded by question marks characters (?)

- Concerning repeated fields, they get unique name each, following: repeaterFieldName[itemRank].repeatedFieldName
e.g ?itemList[5].speed?, will reference speed field, repeated under itemList field, at rank 6 (as first item is always at rank 0).

- Also, it is possible to reference a repeated field with the same rank without giving the full name:
e.g ?speed?, will reference speed field, repeated under the same field as current one and as same rank.