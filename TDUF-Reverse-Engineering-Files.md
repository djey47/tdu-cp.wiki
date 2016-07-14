## PRE-REQUISITES

- Installed TDUF Toolset
- Web browser (easy!)
- Hex Editor software your are comfortable with (optional, but recommended)
- Sense of logic (a little)
- Free time (a bunch)
- Fierceness!
- That's all for now 

## TUTORIALS
If you'd need to remember only one thing: you don't have to know the complete structure of a file to begin playing with it. Favor baby steps! 

### 1. OPENING EXISTING FILE

To achieve this, you will need latest structure (**xxxxxxx-map.json** file) for the file you wanna open. Structures are available in each TDUF release; they are provided as separate download in this thread, as well.
Please note that structures are not always complete - thus providing limited support to what can be read or written in the file. Also when addressing new kind of files, you would start from an existing structure and modify it to suit your needs.

1. Make sure TDUF CLI (command line interface) is started properly
1. Get the file you want to get opened, make it ready (extract it from BNK, then decrypt it with TDUDEC tool if necessary)
1. Locate needed structure file , it is generally named **<file extension>-map.json**. If there's no such file, that means that the structure will have to be found and written. This topic will be addressed in tutorial 4 below.
1. Run following command in TDUF CLI:

    FileTool jsonify -i "C:\Users\Bill\Desktop\Sector-0-2-0-6-A.pmi" -s "C:\Users\Bill\Desktop\PMI-map.json" -o "C:\Users\Bill\Desktop\Sector-0-2-0-6-A.json"

Explanation: 

    FileTool jsonify -i "pathToFileToOpen" -s "pathToStructureFile" -o "pathToNewFileToCreate"

Make sure the new file has been created (**Sector-0-2-0-6-A.json** in current example), else an error report will be written to console.

1. To open this newly created file, use any JSON editor (currently recommending http://jsoneditoronline.org/ )
1. Here are displayed contents: 

![](https://github.com/djey47/tdu-cp/raw/master/resources/wiki/editor_pmi.PNG)

1. That's all for this first tutorial!

### 2. EDITING EXISTING FILE