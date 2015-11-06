# Introduction
When contents under \Euro\Bnk directory and children are modified, that's to say:
- a new bank (BNK) file is added,
- any bank file has size different from original one,

TDU won't just load this bank. In short, there's a system which can't be disabled, tracking list of known banks and their respective size. All that information is stored into directory **\Euro\Bnk\Bnk1.map**.

Good news is that solution exists:
- Magic Map allows existing files to have size different from original ones.
- TDUF Toolset has **MappingTool** to add missing entries in a Bnk1.map file (you should have fetched it already).

So, an updated Bnk1.map file should always be included in a patch, unless no change on banks has been made (very rare case!).

# Generating Bnk1.map from JSON file