# Introduction
When contents under \Euro\Bnk directory and children are modified, that's to say:
- a new bank (BNK) file is added,
- any bank file has size different from original one,

TDU won't just load this bank. In short, there's a system which can't be disabled, tracking list of known banks and their respective size. All that information is stored into directory **\Euro\Bnk\Bnk1.map**.

Good news is that a solution exists:
- Magic Map allows existing files to have size different from original ones.
- TDUF Toolset has **MappingTool** to add missing entries in a Bnk1.map file (you should have fetched it already).

So, an updated Bnk1.map file should always be included in a patch, unless no change on banks has been made (very rare case!).

# Updating Bnk1.map with added files
Your TDU directory should contain all files you want to be added with the patch. Then, use MappingTool from TDUF Command Line.

## Display list of added files:
    MappingTool list-missing -b "<TDU banks dir>"

## Fix Bnk1.map file with added files:  
    MappingTool fix-missing -b "<TDU banks dir>"

, _TDU banks dir_ being location of your TDU Files (e.g C:\Games\Test Drive Unlimited\Euro\Bnk).

# Advanced use

Linux users: you'll find scripts to help you with operations below in **scripts/mapping** directory. 

## Dumping Bnk1.map to JSON file
    FileTool jsonify -i "Bnk1.map" -s "/structures/MAP4-map.json" -o "Bnk1.map.json"

## Make a magic entry
For each entry in the Bnk1.map.json file, you have to set values **size_bytes_1** and **size_bytes_2** to "0".

As proceeding for every single entry in this huge file is cumbersome, you should always start from an already patched Bnk1.map file.

## Generating Bnk1.map from JSON file back
    FileTool applyjson -i "Bnk1.map.json" -s "/structures/MAP4-map.json" -o "Bnk1.map"