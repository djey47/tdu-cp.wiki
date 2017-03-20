# Introduction
When contents under \Euro\Bnk directory and children are modified, that's to say:
- a new bank (BNK) file is added,
- any bank file has size different from original one,

TDU won't just load this bank. In short, there's a system which can't be disabled, tracking list of known banks and their respective size. All that information is stored into directory **\Euro\Bnk\Bnk1.map**.

Good news is that solutions exist:
- Magic Map allows existing files to have size different from original ones.
- TDUF Toolset has **MappingTool** to add missing entries in a Bnk1.map file (you should have fetched it already)
- TDUF Database Editor (v1.12.0 and later) will include check and fix features for individual mappings.

So, an updated Bnk1.map file should always be included in a patch, unless no change on banks has been made (very rare case!).

Linux users: you'll find scripts to help you with operations below in **scripts/mapping** directory. 

# Use in packaging scripts

- Running FULL packaging script will automatically update Bnk1.map file for you (with tools above)
- UPDATE packaging script does not update Bnk1.map; it will be processed later, during install in target environment.

# Updating Bnk1.map with added files
Your TDU directory should contain all files you want to be added with the patch. Then, use MappingTool from TDUF Command Line.

## Display list of added files:
    MappingTool list-missing -b "<TDU banks dir>"

## Fix Bnk1.map file with added files:  
    MappingTool fix-missing -b "<TDU banks dir>"

, _TDU banks dir_ being location of your TDU Files (e.g C:\Games\Test Drive Unlimited\Euro\Bnk).

# Advanced use

## Dumping Bnk1.map to JSON file
    FileTool jsonify -i "Bnk1.map" -s "/structures/MAP4-map.json" -o "Bnk1.map.json"

## Make a magic map
    MappingTool magify -i "Bnk1.map"

## Generating Bnk1.map from JSON file back
    FileTool applyjson -m "Bnk1.map.json" -s "/structures/MAP4-map.json" -o "Bnk1.map"

